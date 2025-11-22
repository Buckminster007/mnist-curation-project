This Notebook demonstrates an iterative, data-centric workflow to audit, cure, and improve the classical MNIST handwritten digit dataset. We shift focus from building a complex model to using a highly accurate specialist model (LeNet-5) as a "Data Auditor" to identify and tag subtle data quality issues.

The project successfully:

Identifies known ambiguities and labeling errors (e.g., the "Spaghetti Nine") in the MNIST dataset.

Quantifies data quality using specialized metrics like Mistakenness and Hardness.

Creates a refined dataset where ambiguous samples are segregated into an "I Don't Know" (IDK) class.

Trains a highly specialized classifier (LeNet-5) adapted to handle this ambiguity.

Exports the final, curated dataset artifact with all associated metadata (embeddings, scores, and tags) using FiftyOne.
