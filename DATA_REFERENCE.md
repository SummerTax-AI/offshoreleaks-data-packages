# ICIJ Offshore Leaks — Comprehensive Data Reference

A single, self-contained reference for the **ICIJ Offshore Leaks Database** as
packaged by this repository: what the data is, how it is modelled, where the
actual files now live, how to load and query it, and a cookbook of
investigative queries.

> This document was assembled by reading every artifact in this repository
> (`README.md`, `README.adoc`, `relate.project-install.json`, the Neo4j
> Browser guides under `documentation/`, the GraphQL schema, the language code
> samples, and the git history). It is meant to be the one file you can read to
> understand the dataset end-to-end.

---

## Table of contents

1. [What the dataset is](#1-what-the-dataset-is)
2. [What is (and isn't) in this repository](#2-what-is-and-isnt-in-this-repository)
3. [The datasets / investigations](#3-the-datasets--investigations)
4. [Data model](#4-data-model)
   - [Node types](#41-node-types)
   - [Relationship types](#42-relationship-types)
   - [Property reference](#43-property-reference)
5. [Where to get the actual data](#5-where-to-get-the-actual-data)
6. [How to load and access the data](#6-how-to-load-and-access-the-data)
7. [Investigative query cookbook](#7-investigative-query-cookbook)
8. [Data quality, caveats, and legal/ethical notes](#8-data-quality-caveats-and-legalethical-notes)
9. [Repository contents map](#9-repository-contents-map)
10. [References](#10-references)

---

## 1. What the dataset is

The **Offshore Leaks Database**, published by the [International Consortium of
Investigative Journalists (ICIJ)](https://offshoreleaks.icij.org/), is a
structured graph of the entities, people, intermediaries, and addresses
extracted from several large leaks of offshore financial records and from
official corporate registries in secrecy jurisdictions.

Headline figures (per the bundled Neo4j Browser guide):

- **800,000+ offshore entities.**
- **500,000+ names** of people and companies behind offshore structures.
- Links to people and companies in **more than 200 countries and territories.**
- Spans data from multiple investigations going back to the 2013 Offshore Leaks
  release.

The stated purpose: "strip away the secrecy that cloaks companies and trusts
incorporated in tax havens and expose the people behind them." The data was
imported into **Neo4j** (a graph database) specifically because the value lies
in the *connections* — who controls what, who shares addresses, who keeps
appearing alongside whom — which graph traversal expresses far more naturally
than relational joins.

> **Important framing from ICIJ:** There are legitimate uses for offshore
> companies and trusts. Inclusion in this database does **not** imply any person
> or entity broke the law or acted improperly. Records come from leaks, not a
> standardized registry, so duplicates and inconsistencies exist — identities
> should be confirmed via addresses or other identifiable information.

---

## 2. What is (and isn't) in this repository

This repo is a **data-package / guide** repo (a fork of
`neo4j-graph-examples/icij-offshoreleaks`). It is the *knowledge and tooling
layer*, not the bulk data.

The raw data files were intentionally removed upstream in commit `352f1bf`
(*"remove data files - now hosted in s3 bucket - updated in OLDB website"*,
2023-12-04). **They have since been restored to this branch** (re-fetched from
ICIJ hosting) and are tracked via **Git LFS** per `.gitattributes`. The vendored
files (~973 MB total):

| Path | Size | Description |
|---|---|---|
| `data/icij-offshoreleaks-4.4.26.dump` | 475 MB | Full Neo4j 4.4 database dump (LFS) |
| `data/icij-offshoreleaks-5.13.0.dump` | 365 MB | Full Neo4j 5.13 database dump (LFS) |
| `raw-data/full-oldb.LATEST.zip` | 73 MB | Full combined database, CSV export (LFS) |
| `raw-data/csv_paradise_papers.2018-02-14.zip` | 30 MB | Paradise Papers, CSV export (LFS) |
| `raw-data/csv_panama_papers.2018-02-14.zip` | 17 MB | Panama Papers, CSV export (LFS) |
| `raw-data/csv_offshore_leaks.2018-02-14.zip` | 10 MB | Offshore Leaks (2013), CSV export (LFS) |
| `raw-data/csv_bahamas_leaks.2017-12-19.zip` | 4.5 MB | Bahamas Leaks, CSV export (LFS) |

Earlier history also tracked dumps targeting Neo4j 4.2 / 4.3 / 4.4
(`icij-offshoreleaks-42/43/44.dump`), as recorded in `relate.project-install.json`.

> **Working with LFS:** to get the actual file contents (not just the pointer
> text), the consumer needs `git-lfs` installed (`git lfs install`); a normal
> `git clone` then materializes the files, or run `git lfs pull`. Without
> git-lfs the working tree holds small pointer files instead of the data.

**Also in the repo** is everything you need to *understand and work with* the
data:

- The **data model** and Neo4j Browser **guides** (`documentation/`).
- A **GraphQL schema** + runnable API server (`graphql/`).
- **Code samples** for connecting from six languages (`code/`).
- Project metadata (`relate.project-install.json`, `README.*`).

See the [repository contents map](#9-repository-contents-map) for the full list.

---

## 3. The datasets / investigations

The database is a **union of several investigations**. Every node carries a
`sourceID` property identifying which investigation it came from — this is the
key you use to scope a query to one leak. Known `sourceID` values and their
origins:

| `sourceID` | Investigation | Year | Primary source(s) |
|---|---|---|---|
| `Panama Papers` | Panama Papers | 2016 | Law firm **Mossack Fonseca** (intermediary code `MOSSFON`) |
| `Paradise Papers` | Paradise Papers | 2017 | Offshore law firm **Appleby**, corporate-services firm Asiaciti, and company registries from ~19 secrecy jurisdictions |
| `Pandora Papers` | Pandora Papers | 2021 | 14 offshore service providers |
| `Bahamas Leaks` | Bahamas Leaks | 2016 | Bahamas corporate registry |
| `Offshore Leaks` | Offshore Leaks | 2013 | Portcullis Trustnet & Commonwealth Trust Limited |

Notes:

- `sourceID` is matched in queries either exactly (`= "Panama Papers"`) or by
  prefix (`STARTS WITH "Pandora Papers"`), because some sources tag records with
  a longer descriptive string. Prefer `STARTS WITH` when in doubt.
- The combined "full" database (`full-oldb`) contains all of the above together.
- The guides ship three dataset-specific query walkthroughs: **Pandora**,
  **Paradise**, and **Panama** (`documentation/*-papers-examples.html`).

---

## 4. Data model

The data is a **property graph**: typed **nodes** connected by typed
**relationships**, each carrying **properties**. The canonical diagram is
`documentation/img/datamodel.png`.

### 4.1 Node types

| Label | Meaning |
|---|---|
| **`Entity`** | The offshore legal entity itself — a company, trust, foundation, or fund created in a low-tax / offshore jurisdiction. |
| **`Officer`** | A person or company that plays a role in an entity — e.g. beneficiary, director, shareholder, protector, nominee. |
| **`Intermediary`** | A go-between (law firm, bank, or middleman) that arranges the creation of offshore entities on behalf of clients. |
| **`Address`** | A registered address, exactly as it appeared in the source records. Shared addresses are a powerful way to link otherwise-disconnected actors. |
| **`Other`** | Catch-all for records that don't fit the four primary types. |

### 4.2 Relationship types

The model is small but expressive. Directions below are as stored
(`-->` = outgoing from the first label).

| Relationship | Pattern | Meaning |
|---|---|---|
| **`officer_of`** | `(:Officer\|:Intermediary)-[:officer_of]->(:Entity)` | The actor holds a role in the entity (director, shareholder, beneficiary, …). The single relationship type collapses many specific roles. |
| **`intermediary_of`** | `(:Intermediary\|:Other)-[:intermediary_of]->(:Entity)` | The intermediary oversaw/arranged the creation of the entity. |
| **`registered_address`** | `(:Entity\|:Officer\|:Intermediary)-[:registered_address]->(:Address)` | Links any actor to its address on file. |
| **`connected_to`** | `(:Officer\|:Intermediary)-[:connected_to]->(:Entity)` | A looser association captured from the records. |
| **`same_name_as`** | `(:Officer\|:Intermediary\|:Other)-[:SAME_NAME_AS]->(:Entity)` | De-duplication hint: nodes that share a name (not necessarily the same real-world actor). |
| **`same_id_as`** | `(:Officer)-[:SAME_ID_AS]->(:Officer)` | De-duplication hint: records sharing an identifier. |

To enumerate the relationship types actually present in your loaded copy
(filtering noise below 1,000 occurrences):

```cypher
MATCH (n)-[r]->(m)
WITH labels(n) AS fromLabel, type(r) AS relType,
     collect(distinct head(labels(m))) AS toLabels, count(*) AS frequency
WHERE frequency > 1000
RETURN fromLabel, relType, toLabels, frequency
ORDER BY frequency DESC;
```

> **Caveat from the guides:** the relationships drawn in the model diagram are
> "just a sample of all the existing ones." The real `officer_of` edges encode a
> wide variety of roles, and historical exports also carried `underlying`
> relationships (e.g. `NOMINEE_DIRECTOR_OF`) that are not part of the current
> simplified model. Always confirm against the copy you load.

### 4.3 Property reference

Properties present vary by source (leaked records are not uniform). The
following is the union of properties documented across the guides and the
GraphQL schema. Treat most as **optional/nullable** except where noted.

#### `Entity`
| Property | Notes |
|---|---|
| `name` | Name of the legal entity. **Required.** |
| `original_name`, `former_name` | Prior names. |
| `jurisdiction`, `jurisdiction_description` | Offshore jurisdiction code and human-readable name. **Required in the GraphQL schema.** |
| `company_type` | Legal/company type. |
| `type` | Record type. |
| `address` | Inline address — populated only when it equals the intermediary's address; otherwise the address lives on a connected `Address` node. |
| `incorporation_date` | Date the entity was incorporated. |
| `inactivation_date`, `struck_off_date`, `dorm_date`, `closed_date` | Lifecycle/event dates. |
| `status` | Current status. |
| `service_provider` | The offshore service provider. |
| `ibcRUC` | Internal registry/company identifier. |
| `country_codes`, `countries` | Associated country/countries. |
| `node_id` | Node identifier. **Required (GraphQL).** |
| `sourceID` | Originating investigation. **Required.** |
| `valid_until` | Provenance/vintage note for the record. **Required.** |
| `note` | Free-text note. |

#### `Officer`
| Property | Notes |
|---|---|
| `name` | **Required.** |
| `country_codes`, `countries` | Associated country/countries. |
| `node_id` | **Required (GraphQL).** |
| `sourceID` | **Required.** |
| `valid_until` | **Required.** |
| `note` | Free-text note. |

#### `Intermediary`
| Property | Notes |
|---|---|
| `name` | **Required.** |
| `address` | Address text. |
| `status` | e.g. active / inactive. |
| `country_codes`, `countries` | Associated country/countries. |
| `node_id` | **Required (GraphQL).** |
| `sourceID` | **Required.** |
| `valid_until` | **Required.** |

#### `Address`
| Property | Notes |
|---|---|
| `address` | The address string as recorded. **Required.** |
| `name` | Display name. |
| `country_codes`, `countries` | Country/countries. |
| `node_id` | **Required (GraphQL).** |
| `sourceID` | **Required.** |
| `valid_until` | **Required.** |

#### `Other`
| Property | Notes |
|---|---|
| `name` | **Required.** |
| `jurisdiction`, `jurisdiction_description` | Jurisdiction. |
| `country_codes`, `countries` | Country/countries. |
| `status`, `note` | Status / free-text note. |
| `node_id`, `sourceID`, `valid_until` | Identifiers / provenance. **Required.** |

---

## 5. Where to get the actual data

The raw data is **vendored into this branch** under `data/` and `raw-data/`
(via Git LFS — see [§2](#2-what-is-and-isnt-in-this-repository)). It is also
hosted by ICIJ, which is the authoritative source for the latest release:

- **Database download portal & search UI:** <https://offshoreleaks.icij.org/>
  (the "Download the database" link provides the current CSV and Neo4j dump
  bundles).
- **Static asset host used by the guides:** `https://offshoreleaks-data.icij.org/`
  (e.g. the guide assets live under
  `https://offshoreleaks-data.icij.org/offshoreleaks/neo4j/guide/...`).

Two delivery formats are published:

1. **Neo4j database dumps** (`.dump`) — a ready-to-load graph database. Versions
   have tracked Neo4j 4.2 → 4.4 and 5.x (most recently `4.4.26` and `5.13.0`).
   Match the dump to your Neo4j version.
2. **CSV exports** (`.zip`) — one CSV per node type plus one CSV for all
   relationships, per investigation, designed to be usable without graph
   tooling. A combined `full-oldb` export contains everything.

> Always check the portal for the latest dated release — the database is
> periodically refreshed as ICIJ adds data and corrections.

---

## 6. How to load and access the data

### Option A — Load a Neo4j dump

**Neo4j Desktop:** add the `.dump` to the project's *Files* section, then choose
*Create new DBMS from dump*.

**Neo4j Server (CLI):**
```shell
bin/neo4j-admin load --from <path-to>.dump [--database "neo4j"]
# (Neo4j 5.x: bin/neo4j-admin database load --from-path <dir> <database>)
```

**Neo4j Aura:** upload the dump via the
[Aura import workspace](https://workspace-preview.neo4j.io/workspace/import).

Recommended plugins (per `relate.project-install.json`): **APOC** and
**Graph Data Science (GDS)** — the latter is required for the PageRank queries
in the cookbook.

### Option B — Import the CSVs

Use Cypher
[`LOAD CSV`](https://neo4j.com/docs/cypher-manual/current/clauses/load-csv/),
the [APOC library](https://neo4j.com/labs/apoc/), or
[other import methods](https://neo4j.com/developer/data-import/). There is one
CSV per node type and one for all relationships per project.

### Option C — Query over Bolt from your language of choice

This repo ships minimal connect-and-query samples (`code/`). All run the same
example traversal:

```cypher
MATCH (a:Officer {name:$name})-[r:officer_of|intermediary_of|registered_address*..10]-(b)
RETURN b.name AS name LIMIT 20
```

with `name = "Ross, Jr. - Wilbur Louis"`. Samples provided:

| Language | File | Driver |
|---|---|---|
| Python | `code/python/example.py` | `neo4j` (`pip install neo4j-driver`) |
| JavaScript | `code/javascript/example.js` | `neo4j-driver` |
| Java | `code/java/Example.java` | `org.neo4j.driver` |
| C# | `code/csharp/Example.cs` | `Neo4j.Driver` |
| Go | `code/go/example.go` | `github.com/neo4j/neo4j-go-driver` |
| GraphQL | `code/graphql/example.js` | `@neo4j/graphql` + Apollo |

### Option D — Run the GraphQL API

`graphql/` is a Node.js server using `@neo4j/graphql` that auto-generates a
GraphQL API from `graphql/schema.graphql`. Set `NEO4J_URI`, `NEO4J_USER`,
`NEO4J_PASSWORD` (and optional `NEO4J_DATABASE`) in `graphql/.env`, then
`npm install && npm run start` → a playground at `localhost:4000`. Example:

```graphql
{
  officers(where: { registered_address: { address_CONTAINS: "Las Vegas" } }) {
    name
    registered_address { address }
    officer_of { name jurisdiction_description }
  }
}
```

---

## 7. Investigative query cookbook

A consolidated, de-duplicated catalog of the Cypher queries from the three
dataset guides. **Scope any query to one investigation** by adding a `sourceID`
predicate, e.g. `WHERE n.sourceID STARTS WITH "Pandora Papers"`. Parameter
placeholders like `$officer` / `$entity` are set in Neo4j Browser with
`:param officer => "Smith"`.

### Explore the schema
```cypher
// Visualize the live meta-graph (node labels + relationship types)
CALL db.schema.visualization();
```

### Counts and overview
```cypher
// Count nodes per type for one source
MATCH (node) WHERE node.sourceID STARTS WITH "Pandora Papers"
RETURN labels(node) AS type, count(*) AS count;
```

```cypher
// Intermediaries with the most connections, broken down by what they connect to
MATCH (i:Intermediary)
WHERE size( (i)--() ) > 100 AND i.sourceID STARTS WITH "Pandora Papers"
MATCH (i)-[connection]-(entity)
RETURN i.name AS intermediary, type(connection) AS relationship,
       head(labels(entity)) AS type, count(*) AS count
ORDER BY count DESC LIMIT 20;
```

```cypher
// Officers controlling the most entities
MATCH (o:Officer)-[:officer_of]->(:Entity)
WHERE o.sourceID STARTS WITH "Pandora Papers"
RETURN o.name, count(*) AS entities
ORDER BY entities DESC LIMIT 10;
```

### Find an intermediary's entities (visual)
```cypher
MATCH (i:Intermediary)-[r:intermediary_of]->(e:Entity)
WHERE i.name CONTAINS "Cordero" AND e.sourceID STARTS WITH "Pandora Papers"
RETURN i, r, e LIMIT 100;
```

### Search for an officer and expand connections
```cypher
// :param officer => "Smith"
// Match the officer
MATCH (o:Officer)
WHERE o.name CONTAINS $officer AND o.sourceID STARTS WITH "Pandora Papers"
RETURN o LIMIT 100;

// 1st-degree: entities the officer is tied to
MATCH (o:Officer)
WHERE o.name CONTAINS $officer AND o.sourceID STARTS WITH "Pandora Papers"
MATCH path = (o)-[r]->(:Entity)
RETURN path LIMIT 100;

// 2nd-degree: entities reachable via a co-officer
MATCH (o:Officer)
WHERE o.name CONTAINS $officer AND o.sourceID STARTS WITH "Pandora Papers"
MATCH path = (o)-[]->(:Entity)<-[]-(:Officer)-[]->(:Entity)
RETURN path LIMIT 100;
```

### Who is behind an entity
```cypher
// :param entity => "Cordero"
MATCH (e:Entity)-[r]-(o:Officer)
WHERE e.name CONTAINS $entity AND e.sourceID STARTS WITH "Pandora Papers"
RETURN * LIMIT 100;
```

### Officers who jointly control entities
```cypher
MATCH (o1:Officer)-[r1]->(e:Entity)<-[r2]-(o2:Officer)
USING JOIN ON e
WHERE id(o1) < id(o2)
  AND NOT o1.name CONTAINS "Limited" AND NOT o1.name CONTAINS "LIMITED"
  AND NOT o2.name CONTAINS "Limited" AND NOT o2.name CONTAINS "LIMITED"
  AND size( (o1)-->() ) > 10 AND size( (o2)-->() ) > 10
WITH o1, o2, count(*) AS freq, collect(e)[0..10] AS entities
WHERE freq > 10
RETURN o1.name, o2.name, freq, [e IN entities | e.name]
ORDER BY freq DESC LIMIT 10;
```

### Shortest path between two people
```cypher
MATCH (a:Officer), (b:Officer)
WHERE a.name CONTAINS 'Smith' AND b.name CONTAINS 'Grant'
WITH a, b LIMIT 20000
MATCH p = allShortestPaths(
  (a)-[:officer_of|intermediary_of|registered_address*..10]-(b))
RETURN p LIMIT 50;
```

### Jurisdiction analysis
```cypher
// Offshore jurisdictions favored by an intermediary
MATCH (i:Intermediary)-[:intermediary_of]->(e:Entity)
WHERE i.name CONTAINS 'Appleby'
RETURN e.jurisdiction_description AS jurisdiction, count(*) AS number
ORDER BY number DESC LIMIT 10;

// Most popular offshore jurisdiction for people connected to a country
MATCH (o:Officer)-->(e:Entity)<-[:intermediary_of]-(i:Intermediary)
WHERE o.country_codes CONTAINS 'USA'
RETURN e.jurisdiction_description AS jurisdiction, count(*) AS number
ORDER BY number DESC LIMIT 10;
```

### Full-text search (requires building the index once)
```cypher
// Create a full-text index across the key text fields
CALL db.index.fulltext.createNodeIndex('offshore',
  ['Officer','Intermediary','Address','Entity'],
  ['name','countries','address','service_provider','former_name','company_type']);

// Simple lookup
CALL db.index.fulltext.queryNodes('offshore','Nike',{limit:10});

// Field-scoped / fuzzy / boolean Lucene syntax
CALL db.index.fulltext.queryNodes('offshore', 'service_provider:"Appleby"', {limit:10});
CALL db.index.fulltext.queryNodes('offshore', 'address:Malta~');          // fuzzy
CALL db.index.fulltext.queryNodes('offshore', '+name:Barcelona +name:Spain'); // boolean

// Combine full-text with a graph expansion
CALL db.index.fulltext.queryNodes("offshore", 'address:"New York"')
YIELD node AS addr
MATCH (addr:Address)<-[:registered_address]-(entity)
RETURN addr, entity LIMIT 50;
```
(Lucene query syntax: <https://www.lucenetutorial.com/lucene-query-syntax.html>)

### Graph analytics (requires the GDS plugin)
```cypher
// PageRank to surface the most "central" entities
CALL gds.pageRank.stream({nodeProjection:'*', relationshipProjection:'*'})
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS node, score
WHERE node:Entity
RETURN node.name AS entity, score
ORDER BY score DESC LIMIT 20;

// Highest-PageRank addresses, ranked by how many entities register there
CALL gds.pageRank.stream({nodeProjection:'*', relationshipProjection:'*'})
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS node, score
WHERE node:Address
WITH node AS address ORDER BY score DESC LIMIT 10
MATCH (address)<-[:registered_address]-(e:Entity)
RETURN address.address, count(e) AS count
ORDER BY count DESC;
```

> A few queries in the original HTML guides contain copy/paste typos (e.g. a
> malformed `MATCH (a:Address)...` line and a missing `WHERE`/`AND` in a couple
> of address/2nd-degree examples). The versions above are the corrected,
> runnable forms.

---

## 8. Data quality, caveats, and legal/ethical notes

- **Not a registry, so expect duplicates and inconsistencies.** The data comes
  from leaked documents, not a normalized corporate registry. The same
  real-world person may appear as multiple `Officer` nodes; the `SAME_NAME_AS` /
  `SAME_ID_AS` edges are *hints*, not guarantees of identity.
- **Confirm identities** using address or other corroborating fields before
  drawing conclusions about a specific person or company.
- **`valid_until` records the vintage** of each record's source — useful for
  understanding how current a given fact is.
- **Inclusion implies nothing improper.** Per ICIJ: offshore entities have many
  legitimate uses; presence in the database is not evidence of wrongdoing.
- **`sourceID` is mandatory discipline.** Because the graph is a union of
  several leaks, almost every analytical query should constrain `sourceID` (or
  deliberately span all of them) to avoid mixing investigations unintentionally.

---

## 9. Repository contents map

```
.
├── README.md                         # Short overview (data hosting pointers)
├── README.adoc                       # Neo4j data-package descriptor + setup guide
├── relate.project-install.json       # Neo4j Desktop/Relate install manifest (dump versions + plugins)
├── DATA_REFERENCE.md                 # ← this file
├── data/                             # Neo4j database dumps (Git LFS)
│   ├── icij-offshoreleaks-4.4.26.dump
│   └── icij-offshoreleaks-5.13.0.dump
├── raw-data/                         # CSV exports, one zip per investigation + combined (Git LFS)
│   ├── full-oldb.LATEST.zip
│   ├── csv_panama_papers.2018-02-14.zip
│   ├── csv_paradise_papers.2018-02-14.zip
│   ├── csv_offshore_leaks.2018-02-14.zip
│   └── csv_bahamas_leaks.2017-12-19.zip
├── bloom/
│   └── icij-offshoreleaks.bloom-perspective   # ⚠ leftover/mismatched perspective (see note)
├── code/                             # Connect-and-query samples
│   ├── python/example.py
│   ├── javascript/example.js
│   ├── java/Example.java
│   ├── csharp/Example.cs
│   ├── go/example.go
│   └── graphql/example.js
├── documentation/                    # Neo4j Browser guides (HTML "slides") + images
│   ├── index.html                    # Landing guide
│   ├── datashape.html                # The data model walkthrough
│   ├── pandora-papers-examples.html  # Pandora investigative queries
│   ├── paradise-papers-examples.html # Paradise investigative queries
│   ├── panama-papers-examples.html   # Panama investigative queries
│   ├── icij-offshoreleaks.neo4j-browser-guide
│   ├── offshoreleaks_guide.css
│   └── img/                          # datamodel.png, example.png, headers, etc.
└── graphql/                          # Runnable GraphQL API over the graph
    ├── schema.graphql                # Authoritative typed schema (Entity/Officer/Intermediary/Address/Other)
    ├── index.js                      # Apollo + @neo4j/graphql server
    ├── package.json
    ├── .env                          # Connection settings (blank)
    └── README.md
```

> **Data-hygiene note:** `bloom/icij-offshoreleaks.bloom-perspective` does **not**
> describe the Offshore Leaks model. Its categories are `Tweet`, `Troll`,
> `Source`, `Hashtag`, `URL` with relationships like `POSTED` / `RETWEETED` —
> i.e. it is a leftover Bloom perspective from an unrelated Twitter/"Russian
> trolls" example dataset. It can be safely ignored or replaced with a
> perspective that matches the `Entity`/`Officer`/`Intermediary`/`Address`/`Other`
> model.

---

## 10. References

- ICIJ Offshore Leaks Database (search + downloads): <https://offshoreleaks.icij.org/>
- ICIJ — Pandora Papers: <https://www.icij.org/investigations/pandora-papers/>
- ICIJ — Paradise Papers: <https://www.icij.org/investigations/paradise-papers/>
- ICIJ — Panama Papers: <https://www.icij.org/investigations/panama-papers/>
- Upstream example repo: `neo4j-graph-examples/icij-offshoreleaks`
- Neo4j Cypher reference card: <https://neo4j.com/docs/cypher-refcard/current/>
- APOC: <https://neo4j.com/labs/apoc/> · Graph Data Science: <https://neo4j.com/docs/graph-data-science/current/>

---

*Generated from a comprehensive read of this repository. Figures and dataset
descriptions reflect ICIJ's published statements as bundled in the guides;
consult the ICIJ portal for the authoritative, most recent release.*
