# Access Control on Graphs

AGE stores each label as a PostgreSQL table, so the usual `GRANT` and row-level security (RLS) apply to graph data. This page shows which Cypher patterns read which tables, and what to add so that a role sees the same rows whichever pattern it uses.

## Label tables and their parents

Every vertex label table inherits from the graph's `_ag_label_vertex` table, and every edge label table from `_ag_label_edge`.

| Cypher pattern | Table it reads | Privileges and policies that apply |
| --- | --- | --- |
| `MATCH (n:Person)` | `"Person"` | `"Person"` |
| `MATCH (n)`, or an untyped endpoint such as `(b)` in `(a:Person)-[:KNOWS]->(b)` | `_ag_label_vertex`, with its children | `_ag_label_vertex` only |
| `MATCH ()-[e:KNOWS]->()` | `"KNOWS"`, and `_ag_label_vertex` for the endpoints | `"KNOWS"` and `_ag_label_vertex` |
| `MATCH ()-[e]->()` | `_ag_label_edge`, with its children | `_ag_label_edge` only |
| Variable-length paths such as `[:KNOWS*1..3]` | the global graph cache | each label's privileges and policies, when `age.enforce_rls_in_traversal` is on (added in [#2561](https://github.com/apache/age/pull/2561), on by default) |

When PostgreSQL reads a parent table, it checks the parent's privileges and policies, not those of the child tables (see [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)). A policy on `"Person"` therefore does not hide a row that is read through `_ag_label_vertex`.

## Example

A role that may read `Person` and `KNOWS`, with a policy that hides one person:

```postgresql
SELECT create_graph('docg');
SELECT * FROM cypher('docg', $$
    CREATE (:Person {name: 'ann'})-[:KNOWS]->(:Person {name: 'secret'})
$$) AS (a agtype);

CREATE ROLE reader LOGIN;
GRANT USAGE ON SCHEMA docg, ag_catalog TO reader;
GRANT SELECT ON ALL TABLES IN SCHEMA ag_catalog TO reader;
GRANT SELECT ON docg."Person", docg."KNOWS",
                docg._ag_label_vertex, docg._ag_label_edge TO reader;

ALTER TABLE docg."Person" ENABLE ROW LEVEL SECURITY;
CREATE POLICY hide_secret ON docg."Person" FOR SELECT
    USING (properties::text NOT LIKE '%secret%');
```

As `reader`, the same one-hop path gives different answers:

| Query | Rows |
| --- | --- |
| `MATCH (a:Person)-[:KNOWS]->(b:Person) RETURN b` | 0 |
| `MATCH (a:Person)-[:KNOWS]->(b) RETURN b` | 1, the hidden person |
| `MATCH (a:Person)-[:KNOWS*1]->(b) RETURN b` | 0 |
| `MATCH ()-[e:KNOWS]->() RETURN e` | 1 |

## Making every pattern agree

Put the label's condition on the parent table too, and let the parent check each child's own `SELECT` privilege through `tableoid`:

```postgresql
ALTER TABLE docg._ag_label_vertex ENABLE ROW LEVEL SECURITY;
CREATE POLICY via_parent ON docg._ag_label_vertex FOR SELECT
    USING (has_table_privilege(tableoid, 'SELECT')
           AND (tableoid <> 'docg."Person"'::regclass
                OR properties::text NOT LIKE '%secret%'));
```

With this policy, every query in the table above returns 0 rows for `reader`, `MATCH (n)` returns only `ann`, and a vertex label that `reader` has no `SELECT` on is no longer read through the parent. Edge labels need the same policy on `_ag_label_edge`.

Keep in mind:

- Enabling RLS on a parent table without any policy hides every row of the graph from roles that are subject to RLS.
- Each label policy has to be repeated in the parent's policy. Keep them together, for example in the script that creates the label.
- Superusers, table owners and roles with `BYPASSRLS` are not subject to these policies.
