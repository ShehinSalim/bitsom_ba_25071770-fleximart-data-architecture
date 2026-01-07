# NoSQL Database Analysis for FlexiMart

## 1. Section A: Limitations of Relational Databases (RDBMS)

Relational databases such as MySQL are well suited for structured and consistent data, but they struggle when handling highly diverse and evolving product information. In FlexiMart’s product catalog, different categories require different attributes. For example, smartphones include RAM, storage, processor, and camera specifications, while fashion products include size, material, fit, and color. Representing this diversity in a relational schema would require either a very wide table with many nullable columns or multiple subtype tables, increasing schema complexity and maintenance effort.

Relational databases also face challenges with frequent schema changes. Introducing new product types or attributes requires ALTER TABLE operations, which can be expensive and disruptive in production environments. Additionally, storing customer reviews in an RDBMS requires separate tables and multiple joins to retrieve product details along with reviews, negatively impacting query performance and increasing query complexity.

---

## 2. Section B: Benefits of MongoDB for FlexiMart

MongoDB addresses these challenges through its document-oriented and schema-flexible design. Each product is stored as a single document, allowing different products to have different attributes without enforcing a fixed structure. This makes MongoDB ideal for FlexiMart’s diverse catalog, where electronics, fashion, and other categories require different data models.

MongoDB supports embedded documents, enabling customer reviews to be stored directly inside product documents. This design simplifies data retrieval and improves read performance, as product details and reviews can be fetched in a single query without joins. MongoDB also supports horizontal scalability through sharding, allowing FlexiMart to scale its product catalog and review data efficiently as the business grows.

---

## 3. Section C: Trade-offs of Using MongoDB

One disadvantage of MongoDB is weaker support for complex relational transactions compared to traditional relational databases. While MongoDB supports multi-document transactions, they are generally less efficient for workloads that require strong relational consistency.

Another drawback is data duplication. Embedding related data such as reviews within product documents can increase storage usage and make updates more complex if the same information must be maintained in multiple places. Careful schema design is required to balance performance and maintainability.
