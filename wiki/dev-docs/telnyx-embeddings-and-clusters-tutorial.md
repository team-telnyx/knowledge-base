---
title: Telnyx Embeddings and Clusters Tutorial
summary: Learn how to use Telnyx embeddings and clusters to identify common themes
  in your data. After embedding documents in a Telnyx storage bucket, you can compute
  clusters via the AI Clusters API, tuning parameters like min_cluster_size and min_subcluster_size
  to discover broad themes and niche subtopics, as demonstrated with The Great Gatsby.
sources:
- url: https://developers.telnyx.com/docs/inference/clusters
updated_at: 2026-12-15T16:10:12Z
---

# Telnyx Embeddings and Clusters Tutorial

Learn how to use Telnyx embeddings and clusters to identify common themes in your data. After embedding documents in a Telnyx storage bucket, you can compute clusters via the AI Clusters API, tuning parameters like min_cluster_size and min_subcluster_size to discover broad themes and niche subtopics, as demonstrated with The Great Gatsby.

## Embeddings and Clusters

Embeddings are numerical representations of concepts within text, image, or audio data that encode meaning into real-valued vectors, so that words closer in vector space are expected to be similar in meaning. Quantifying the semantic similarity of your data opens up possibilities such as searching for similar content within a Telnyx storage bucket. This tutorial focuses on another application of embeddings: analyzing how your semantic data is clustered, which provides insight into common themes and niche subtopics.

The image below shows clusters of embeddings computed for the novel The Great Gatsby.

![Clusters of embeddings computed for The Great Gatsby](/assets/images/gatsby-cluster.png)

## Prerequisites: embed your documents

Embedding your content in a Telnyx storage bucket is a prerequisite for computing clusters. For more information, see the [Embeddings](https://developers.telnyx.com/docs/inference/embeddings) tutorial.

## Identify clusters

Once your documents are embedded, you can compute clusters via API. The optional `prefix` and `files` parameters let you specify a subset of your bucket to cluster.

The `min_cluster_size` and `min_subcluster_size` parameters control how clusters are identified:

- Top-level clusters identify broad themes. Choose `min_cluster_size` based on the minimum data points you want to constitute a broader theme.
- Sub-clusters identify more specific topics within a broader theme. Choose `min_subcluster_size` based on the minimum data points you want to constitute a more niche subtopic.

## Example: The Great Gatsby

To demonstrate embedding and clustering a Telnyx storage bucket, we use the text from The Great Gatsby.

### Upload to Telnyx Storage

You can upload objects to Telnyx's S3-Compatible storage API using the [quickstart](https://developers.telnyx.com/docs/cloud-storage/quick-start) or the [drag-and-drop interface in the portal](https://portal.telnyx.com/#/storage/buckets).

### Embed your documents

Once uploaded, you can [embed them via API](https://developers.telnyx.com/api-reference/embeddings/embed-documents#embed-documents) or by clicking the "Embed for AI Use" button in the portal. Behind the scenes, each document is processed into chunks, and each chunk becomes a single data point used in the clustering step.

### Compute clusters

You can compute multiple clusterings on the same data, which is helpful for tweaking parameters to find the best clusters. Example API request:

```
curl --request POST \
  --url https://api.telnyx.com/v2/ai/clusters \
  --header "Authorization: Bearer $TELNYX_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
    "bucket": "cluster-gatsby",
    "min_cluster_size": 50,
    "min_subcluster_size": 10
  }'
```

The response contains a `task_id`:

```
{"data":{"task_id":"04dd624f-c9b3-4fc8-8cec-492c8696e9ea"}}
```

### Inspect clusters

Use the returned `task_id` to view the clusters structured as JSON:

```
curl --request GET \
  --url "https://api.telnyx.com/v2/ai/clusters/04dd624f-c9b3-4fc8-8cec-492c8696e9ea?show_subclusters=true" \
  --header "Authorization: Bearer $TELNYX_API_KEY"
```

Pass `top_n_nodes` to include the top N most central data points for each cluster. You can also view a simple graph of the clusters:

```
curl --request GET \
  --url "https://api.telnyx.com/v2/ai/clusters/04dd624f-c9b3-4fc8-8cec-492c8696e9ea/graph" \
  --header "Authorization: Bearer $TELNYX_API_KEY" --output clusters.png
```

To look at a cluster's subclusters, pass the `cluster_id` query parameter. The image below shows the sub-clusters related to the cluster for "Daisy's Past":

![Sub-clusters related to the cluster for Daisy's Past](/assets/images/gatsby-daisy-subcluster.png)

The initial parameters can have a large effect on the computed clusters, and the right clusters depend heavily on your data set and goals, so you may need to iterate to find what works best. Raising `min_cluster_size` generally results in broader, more generic clusters, and you can compute as many configurations over your data as you like.
