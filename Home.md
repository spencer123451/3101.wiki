# DSA3101
## AI-Powered Knowledge Graph Generation from Enterprise Content Management Systems

INSTRUCTIONS:
### 1.⁠ ⁠Home Page
○ Project overview and objectives
○ Team members and their roles
○ Quick links to key sections

### 2.⁠ ⁠Business Understanding
○ Detailed description of the business problem
○ Key stakeholders and their needs
○ Success criteria for the project

### 3.⁠ ⁠Data
○ Data sources and collection methods
○ Data dictionary
○ Initial data exploration findings
○ Data quality assessment
Understanding
○ Data cleaning processes
○ Feature engineering techniques
○ SQL queries used for data transformation (with explanations)
○ Final dataset structure

### 5.⁠ ⁠Modeling
○ Modeling techniques considered


○ Model selection criteria
Selecting a model for entity and relationship extraction, especially with unstructured and messy data, involves evaluating several key criteria to ensure that the model is effective, scalable, and suitable for the specific use case. Here are some primary criteria to consider:

1. Accuracy and Precision in Entity and Relationship Extraction

Entity Recognition Accuracy: The model should correctly identify entities in text, even with noise or varied formats. High precision and recall for named entity recognition (NER) are critical.

Relationship Extraction Precision: The model should reliably identify relationships between entities, reducing false positives. For messy data, tolerance to noise and the ability to contextualize relationships is important.

2. Ability to Handle Unstructured and Noisy Data

Robustness to Variability: The model should perform well across diverse text structures and types (e.g., scanned documents, social media, reports) common in unstructured data.

Noise Reduction Capability: Effectiveness in filtering out irrelevant information and identifying core relationships is valuable, especially in noisy data.

3. Scalability and Performance Efficiency

Computational Requirements: The model should work within available resources and handle large volumes of data without excessive latency.
Batch Processing and Parallelization: For high data throughput, models that support batch processing or can leverage parallel processing are ideal.

Distributed Computing Compatibility: Especially useful for large enterprise content management (ECM) systems, the model should scale with distributed systems.

4. Community and Relationship Structure Metrics

Modularity and Community Detection: For knowledge graph applications, models that identify distinct communities (as reflected in modularity) can reveal underlying clusters in data.

Clustering Coefficient and Connectivity: These metrics assess the local neighborhood structure in graphs, which can be important if the application requires identifying tightly connected groups.

5. Cross-Domain and Cross-Lingual Capabilities

Transfer Learning and Domain Adaptability: In complex domains, models pre-trained on generic data may need fine-tuning. Transfer learning potential makes adapting models to domain-specific vocabularies more feasible.

Multi-Language Support: If the ECM system includes multilingual data, cross-lingual model capabilities (or support for multilingual embeddings) will expand the model's usefulness.

6. Consistency and Ambiguity Handling

Entity Disambiguation and Resolution: Effective handling of ambiguous entities, such as names or terms with multiple meanings, is essential to avoid false relationships in a knowledge graph.

Consistency in Relationship Mapping: The model should ensure that relationships are consistently identified across similar contexts, minimizing conflicting information.

7. Evaluation and Interpretability Metrics

Evaluation Metrics: In addition to standard accuracy metrics, use domain-specific metrics like modularity, density, and assortativity if building a knowledge graph. Embedding-based metrics like cosine similarity or semantic similarity scores (e.g., BERTScore) can measure relevance in relationship extraction.

Interpretability: Models that provide interpretable outputs help validate results and ensure that entities and relationships are logically coherent and transparent to users.

8. Compatibility with Knowledge Graph Construction and Integration

Ontology and Schema Alignment: For effective knowledge graph construction, models should align well with ontology management systems, ensuring extracted entities and relationships map to predefined schema.

Support for External Knowledge Integration: If linking to external databases or knowledge sources (e.g., Wikidata, DBpedia), the model should support such integrations to enrich the knowledge graph.

9. Flexibility in Customization and Fine-Tuning

Customization Options: Models with flexible architecture allow fine-tuning on specific entities or relationship types, which can enhance relevance in specialized contexts.

Open-Source Availability: Open-source models often allow more customization and adaptation to specialized domains compared to closed-source alternatives.

10. Cost and Maintenance Requirements

Training and Maintenance Costs: Consider computational and human resources required for initial setup, fine-tuning, and ongoing model maintenance.

Support and Documentation: Reliable support and thorough documentation are helpful, particularly if complex configuration or customization is required.

○ Detailed description of the chosen model(s)

**Mistral**

Modularity Score (0.982 for Mistral): Mistral’s high modularity score indicates its strong performance in organizing entities into well-defined communities. This suggests that Mistral is quite good at distinguishing distinct clusters or themes in the relationships among entities, which is especially helpful when working with unstructured, messy data where underlying connections might not be immediately apparent.

Clustering Coefficient (0.0176 for Mistral): Although Mistral's clustering coefficient is lower than Llava's, clustering coefficient measures local density around nodes, not global separation into communities. Lower local clustering may be less critical in scenarios where distinct clusters or communities are more valuable than close-knit small groups. In a messy dataset, global coherence (as indicated by modularity) can be more important than local clustering.

Average Degree Centrality and Density: Both metrics are on the lower side for Mistral (0.000371). This reflects that Mistral's graph is more sparsely connected, which could imply it’s filtering out unnecessary connections, focusing more on significant relationships rather than noise. For unstructured data, a sparse graph can prevent overwhelming users with excessive connections and instead highlight core relationships.

Assortativity (0.0963 for Mistral): Positive assortativity means Mistral’s graph has a slight tendency for similar nodes to be connected, which is beneficial in relationship extraction for messy data, as it suggests a natural grouping of similar entities. This can help identify dominant relationship patterns and facilitate easier grouping of entities in the knowledge graph.

In summary, Mistral appears well-suited for identifying key relationships and distinct communities in messy data. Its strong modularity and positive assortativity suggest it provides structured insights into the data’s organization, though it may trade off some degree of local clustering. This balance seems appropriate for high-level relationship extraction and organizing unstructured data into a manageable format.

**Graphrag**

○ Model performance metrics and interpretation

**Mistral**

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-9b1902e9-7fff-ed7b-68c7-171a58979f42">
Metric | Mistral | Llava
-- | -- | --
Modularity score | 0.982 | 0.785000
Clustering coefficient | 0.0176 | 0.024288
Average degree centrality | 0.000371 | 0.002030
Density | 0.000371 | 0.002030
Assortativity | 0.0963 | -0.004536

</b>

Community Detection: Mistral's higher modularity may make it preferable for distinguishing communities in noisy data.

Resource Efficiency: A model that balances accuracy with efficiency in distributed settings could be prioritized for high-volume extraction.

Consistency: If a model like Llava shows better entity disambiguation, it may be preferred for complex, ambiguity-prone data.

### 6.⁠ ⁠Evaluation
○ Evaluation of model performance against business objectives



○ Limitations of the current approach

○ Suggestions for model improvements

### 7.⁠ ⁠Deployment
○ API documentation
■ Endpoints
■ Request/response formats
■ Usage examples
○ Instructions for running the Docker container
○ Monitoring and maintenance considerations

### 8.⁠ ⁠Technical Implementation
○ Repository structure
○ Setup instructions
○ Dependency management
Preparation
○ Code style guide adherence

### 9.⁠ ⁠Analytical Findings
○ Key insights from the data analysis
○ Visualizations and their interpretations
○ Answers to the business questions

### 10.⁠ ⁠Recommendations
○ Prioritized list of recommendations
○ Implementation roadmap
○ Expected impact of each recommendation

### 11.⁠ ⁠Future Work
○ Areas for further research
○ Potential enhancements to the current solution

### 12.⁠ ⁠Lessons Learned
○ Challenges faced and how they were overcome
○ Insights gained during the project
○ Reflections on the team's approach and process

### 13.⁠ ⁠References
○ Citations for any external sources used
○ Links to relevant documentation or research papers

### 14.⁠ ⁠Appendices
○ Any additional information that doesn't fit into the main sections
○ Detailed technical explanations or proofs, if necessary

Guidelines for the Wiki:
● Use clear, concise language appropriate for both technical and non-technical readers
● Include a table of contents for easy navigation
● Use internal links to connect related information across pages
● Incorporate visuals (charts, diagrams, screenshots) to illustrate key points
● Maintain consistent formatting throughout the wiki
● Regularly update the wiki as the project progresses
● Ensure all team members contribute to and review the wiki content