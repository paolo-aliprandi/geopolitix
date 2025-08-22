# GeopolitixGraph — MVP Spec, Data Model & React Prototype

## 1) Vision

Interactive, time-aware world graph of interstate ties. Nodes = countries; edges = relationships (diplomatic, commercial, strategic, conflict, etc.). Users can:

* Filter by relationship type(s)
* See edge polarity (cooperative vs. adversarial) and intensity via color/width
* Scrub a time slider to view snapshots or animate changes
* Click a country to see its ego-network and supporting sources

---

## 2) Core Data Model

**Country (Node)**

* `id` (ISO-3166 alpha-3)
* `name`
* `region`
* Optional: coordinates (centroid), flags, memberships (EU, NATO, AU, ASEAN, etc.)

**Relationship (Edge)** — *bitemporal* (validity over time)

* `id`
* `source` (Country ISO3)
* `target` (Country ISO3)
* `type` (enum): `diplomatic`, `commercial`, `strategic`, `military`, `conflict`, `sanction`, `treaty`, `aid`, `vote_affinity`
* `direction` (enum): `undirected` | `source→target` (e.g., sanctions can be directed)
* `score` (float, -1.0 .. +1.0): negative = adversarial, positive = cooperative
* `magnitude` (float ≥0): size/weight (e.g., trade volume, troops)
* `start_date`, `end_date` (null = open-ended)
* `sources`: array of `{title, url, date, reliability}`
* `meta`: `{notes, treaty_name, commodity, alliance_name, vote_session, ...}`

**Indexing**

* Temporal: composite index on `(source, target, type, start_date, end_date)`
* Search: trigram/FTS on `treaty_name`, `notes`

---

## 3) Storage Options

### Option A — Neo4j (recommended for MVP)

* Natural graph querying, good dev UX
* Temporal snapshots via date filtering on edge properties
* Use **Neo4j GraphQL** to autogenerate GraphQL API

### Option B — Postgres (+ TimescaleDB)

* Store edges in tables; use range types for validity intervals
* Good if you need SQL/BI; pair with **Hasura** for GraphQL

---

## 4) API Shape (GraphQL)

```graphql
# Countries
 type Country { id: ID!, name: String!, region: String, lat: Float, lon: Float }

# Relationships (time-aware)
 enum RelationType { DIPLOMATIC COMMERCIAL STRATEGIC MILITARY CONFLICT SANCTION TREATY AID VOTE_AFFINITY }
 enum Direction { UNDIRECTED DIRECTED }

 type SourceRef { title: String, url: String, date: String, reliability: Float }

 type Relationship {
   id: ID!
   source: Country!
   target: Country!
   type: RelationType!
   direction: Direction!
   score: Float!  # -1..+1
   magnitude: Float
   startDate: String
   endDate: String
   sources: [SourceRef!]
   meta: JSON
 }

 type Query {
   countries: [Country!]!
   snapshot(date: String!, types: [RelationType!], minAbsScore: Float): [Relationship!]!
   ego(id: ID!, date: String!): [Relationship!]!
 }
```

---

## 5) Scoring Framework

Combine multiple signals into a single normalized score `S ∈ [-1, +1]`.

**Examples**

* Diplomatic presence: (+) embassies, summits; (–) expulsions, recall of ambassador
* Commercial: trade intensity (log-scaled), FDI flows; (–) export bans, tariffs
* Strategic/Military: alliances, joint exercises; (–) militarized disputes, sanctions
* Voting affinity: UNGA ideal-point similarity (scaled to \[–1, +1])

**Aggregation**

```
S = w_d * z_diplomatic + w_c * z_commercial + w_s * z_strategic + w_v * z_vote
where Σw = 1, and each z_k is z-scored then squashed via tanh
```

Keep raw components for transparency; show per-edge breakdown on hover.

**Color & Width**

* Color gradient: red (–1) → gray (0) → blue (+1)
* Edge width: function of `magnitude` (e.g., trade volume)

---

## 6) Frontend (Next.js + React)

**Libs**: `react-force-graph` (3D/2D), `d3-scale`, `lucide-react`, `framer-motion`, `tailwindcss`, `shadcn/ui`.

**Main UI**

* Top bar: date slider (with play/pause), type multiselect, score threshold, legend
* Graph canvas: pan/zoom, click node = focus ego-network
* Side panel: country summary and selected edge details with source links

---

## 7) Time Handling

* **Snapshot query**: return edges where `start_date ≤ t` and (`end_date` is null or `end_date ≥ t`)
* **Animation**: step through months/quarters; tween color/width; optional trail to show changes

---

## 8) Data Ingestion (ETL)

**Potential sources for MVP** *(mix of structured + curated)*

* Country list: ISO-3166
* Trade flows: UN Comtrade / World Bank (aggregate for magnitude)
* Alliances/treaties: COW (ATOP), NATO/EU memberships
* Sanctions: EU Sanctions Map / US OFAC (directed negative edges)
* Diplomacy: embassy presence, ambassador recalls (curated)
* UN voting similarity: research datasets (vote-affinity edges)

**Pipeline**

1. Extract (CSV/JSON/API) → staging
2. Normalize (ISO3 codes), map to edge `type`
3. Compute `score` + `magnitude`, attach `start_date`/`end_date`
4. Upsert into DB; record provenance

---

## 9) Analytics / Queries

* "Which countries gained the most partners (Δdegree) after 2015?"
* "Top negative ties in 2022 among G20"
* "Bridge nodes connecting rival blocs (betweenness on filtered subgraph)"

---

## 10) React Prototype (Client-Side, Mock Data)

> Drop this into a Next.js/React app. It renders a force graph with a date slider, type filter, and dynamic edge coloring. Replace `mockEdges` with API data.

```tsx
// app/geopolitix/page.tsx (Next.js App Router)
"use client";
import React, { useMemo, useRef, useState, useEffect } from "react";
import dynamic from "next/dynamic";
import { motion } from "framer-motion";
import { Slider } from "@/components/ui/slider"; // shadcn/ui
import { Button } from "@/components/ui/button";
import { Checkbox } from "@/components/ui/checkbox";
import { Play, Pause, RefreshCw } from "lucide-react";
import * as d3 from "d3";

const ForceGraph2D = dynamic(() => import("react-force-graph").then(m => m.ForceGraph2D), { ssr: false });

type Country = { id: string; name: string; region?: string };
type RelationType = "diplomatic" | "commercial" | "strategic" | "military" | "conflict" | "sanction" | "treaty" | "aid" | "vote_affinity";

type Relationship = {
  id: string;
  source: string; // ISO3
  target: string; // ISO3
  type: RelationType;
  score: number; // -1..+1
  magnitude?: number;
  startDate?: string; // YYYY-MM-DD
  endDate?: string | null;
};

const mockCountries: Country[] = [
  { id: "USA", name: "United States" },
  { id: "CHN", name: "China" },
  { id: "RUS", name: "Russia" },
  { id: "DEU", name: "Germany" },
  { id: "FRA", name: "France" },
  { id: "UKR", name: "Ukraine" },
];

const mockEdges: Relationship[] = [
  { id: "e1", source: "USA", target: "DEU", type: "strategic", score: 0.8, magnitude: 0.7, startDate: "2000-01-01", endDate: null },
  { id: "e2", source: "USA", target: "CHN", type: "commercial", score: 0.2, magnitude: 1.0, startDate: "2001-01-01", endDate: null },
  { id: "e3", source: "USA", target: "RUS", type: "sanction", score: -0.8, magnitude: 0.5, startDate: "2014-03-01", endDate: null },
  { id: "e4", source: "RUS", target: "UKR", type: "conflict", score: -1.0, magnitude: 0.9, startDate: "2014-02-01", endDate: null },
  { id: "e5", source: "DEU", target: "FRA", type: "treaty", score: 0.9, magnitude: 0.6, startDate: "1963-01-22", endDate: null },
  { id: "e6", source: "CHN", target: "RUS", type: "strategic", score: 0.5, magnitude: 0.6, startDate: "2019-06-01", endDate: null },
];

const REL_TYPES: RelationType[] = ["diplomatic","commercial","strategic","military","conflict","sanction","treaty","aid","vote_affinity"];

export default function GeopolitixPage() {
  const [date, setDate] = useState<number>(2010); // year-based slider for demo
  const [playing, setPlaying] = useState(false);
  const [activeTypes, setActiveTypes] = useState<Set<RelationType>>(new Set(["commercial","strategic","sanction","conflict","treaty"]));
  const [minAbsScore, setMinAbsScore] = useState(0.0);
  const fgRef = useRef<any>();

  // Color scale: red (-1) → gray (0) → blue (+1)
  const colorScale = useMemo(() => d3.scaleLinear<string>()
    .domain([-1, 0, 1])
    .range(["#e11d48", "#9ca3af", "#2563eb"]), []);

  const widthScale = useMemo(() => d3.scaleSqrt()
    .domain([0, 1])
    .range([0.5, 6]), []);

  const nodes = mockCountries.map(c => ({ id: c.id, name: c.name }));

  const filteredLinks = useMemo(() => {
    const cutoffDate = new Date(`${Math.round(date)}-12-31`).getTime();
    return mockEdges.filter(e => {
      if (!activeTypes.has(e.type)) return false;
      if (Math.abs(e.score) < minAbsScore) return false;
      const s = e.startDate ? new Date(e.startDate).getTime() : -Infinity;
      const en = e.endDate ? new Date(e.endDate).getTime() : Infinity;
      return s <= cutoffDate && cutoffDate <= en;
    });
  }, [date, activeTypes, minAbsScore]);

  useEffect(() => {
    if (!playing) return;
    const id = setInterval(() => setDate(d => (d >= 2025 ? 1960 : d + 1)), 700);
    return () => clearInterval(id);
  }, [playing]);

  return (
    <div className="p-4 space-y-4">
      <header className="flex items-center gap-3">
        <motion.h1 layout className="text-2xl font-semibold">GeopolitixGraph</motion.h1>
        <div className="ml-auto flex items-center gap-2">
          <Button onClick={() => setPlaying(p => !p)} variant="secondary" size="sm">
            {playing ? <Pause className="w-4 h-4"/> : <Play className="w-4 h-4"/>}
          </Button>
          <Button onClick={() => setDate(1960)} variant="ghost" size="sm"><RefreshCw className="w-4 h-4"/></Button>
        </div>
      </header>

      <section className="grid grid-cols-1 lg:grid-cols-4 gap-4">
        <aside className="lg:col-span-1 space-y-4">
          <div className="p-4 rounded-2xl shadow bg-white">
            <div className="font-medium mb-2">Year: {Math.round(date)}</div>
            <Slider defaultValue={[date]} min={1960} max={2025} step={1} value={[date]} onValueChange={(v) => setDate(v[0])} />
          </div>

          <div className="p-4 rounded-2xl shadow bg-white space-y-2">
            <div className="font-medium">Relation Types</div>
            <div className="grid grid-cols-2 gap-2">
              {REL_TYPES.map(rt => (
                <label key={rt} className="flex gap-2 items-center text-sm">
                  <Checkbox
                    checked={activeTypes.has(rt)}
                    onCheckedChange={(ck) => {
                      const next = new Set(activeTypes);
                      if (ck) next.add(rt); else next.delete(rt);
                      setActiveTypes(next);
                    }}
                  />
                  <span className="capitalize">{rt.replace("_"," ")}</span>
                </label>
              ))}
            </div>
          </div>

          <div className="p-4 rounded-2xl shadow bg-white">
            <div className="font-medium">Min |score|</div>
            <Slider min={0} max={1} step={0.05} value={[minAbsScore]} onValueChange={(v)=>setMinAbsScore(v[0])}/>
            <div className="text-sm mt-1">{minAbsScore.toFixed(2)}</div>
          </div>

          <div className="p-4 rounded-2xl shadow bg-white text-sm">
            <div className="font-medium mb-2">Legend</div>
            <div className="flex items-center gap-2"><span className="w-3 h-px bg-[#e11d48]"/> Adversarial</div>
            <div className="flex items-center gap-2"><span className="w-3 h-px bg-[#9ca3af]"/> Neutral</div>
            <div className="flex items-center gap-2"><span className="w-3 h-px bg-[#2563eb]"/> Cooperative</div>
          </div>
        </aside>

        <main className="lg:col-span-3 h-[70vh] rounded-2xl shadow bg-white">
          <ForceGraph2D
            ref={fgRef}
            graphData={{ nodes, links: filteredLinks }}
            nodeLabel={(n: any) => n.name}
            nodeAutoColorBy="region"
            linkDirectionalParticles={1}
            linkColor={(l: any) => colorScale(l.score)}
            linkWidth={(l: any) => widthScale(l.magnitude || 0.3)}
            cooldownTicks={100}
            onEngineStop={() => fgRef.current?.zoomToFit(400)}
          />
        </main>
      </section>
    </div>
  );
}
```

---

## 11) Roadmap

**Week 1–2**: polish data model; stand up Neo4j + GraphQL; seed with ISO + a handful of curated relationships

**Week 3–4**: ingest trade flows & alliances; implement snapshot & ego queries; replace mock data in UI

**Week 5–6**: scoring v1 + explainability panel; add sanctions & UN voting; export PNG/CSV

**Stretch**: user annotations; compare scenarios; auto storytelling ("Top 5 shifts this decade")

---

## 12) Nice-to-Haves

* Map overlay (orthographic projection) with arcs (deck.gl) as an alt view
* Clustering by bloc (community detection) with time-aware transitions
* Per-country dashboard with sparkline of net sentiment over time
