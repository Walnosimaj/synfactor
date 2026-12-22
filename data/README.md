# USPTO demo v1

The two TSVs describe **1,000,000 combinations** from 11,570 rows in 32 groups.
Groups r1–r30 have 125 × 250 choices each. Groups r31 and r32 have
125 × 10 × 25 choices each. Matching U and Np markers define single-bond
joins. The reaction table supplies two connector-joining patterns. Counts
refer to routes. They do not establish distinct molecules, experimental
feasibility or commercial availability.

The fragments derive from Daniel Lowe's [Chemical reactions from US patents
(1976–Sep2016), v1](https://doi.org/10.6084/m9.figshare.5104873.v1), grants
archive 8664379, registered as [CC0 1.0](https://api.datacite.org/dois/10.6084/m9.figshare.5104873.v1).
The source archive SHA-256 is
`d10f8ecb013d3f7bc85abdf6a8c5da8a7dd992931c1fda5db14fbd764343bc4e`.
Product structures were sampled, screened, fragmented and grouped by compatible
attachment sites. This demo selects one layout per group and assigns new row IDs.
The groups and joins are computational examples derived for this demo.
Use both versioned files together. Rebuild indexes and learned models when
switching datasets. Old scores and row IDs are not comparable.

| File | SHA-256 |
| --- | --- |
| `uspto_demo_1m_v1.tsv` | `279a0a8ded3cb6370b17c314e6f516a9d5a4f23d2dc6f498bc7cee0333cb5a5b` |
| `uspto_demo_1m_v1.reactions.tsv` | `64b8a099d316d66f3057bf639fea5a36e4cd5a7802042322081aea6997d291db` |
