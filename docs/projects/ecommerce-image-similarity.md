---
title: Ecommerce Image Similarity Project
description: How Franco Betteo built a visual product similarity system for an ecommerce catalog using image embeddings, FAISS, and an API.
---

# Ecommerce product similarity from catalog images

## The problem

A retailer needed a way to find related products within a catalog using product photos. A useful result would help staff locate alternatives when responding to customers and could support other product discovery workflows.

## My role and approach

I built the image retrieval pipeline and API. The implementation had three parts:

1. Collect the catalog images.
2. Generate visual embeddings and index them with FAISS. I compared CLIP and ResNet representations during development.
3. Expose an API that takes an article ID and returns similar catalog items.

The [technical article](../writing/posts/ml-image-similarity-ecommerce.md) describes the implementation in more detail. A [portfolio demo](https://huggingface.co/spaces/fbetteo/fashion_similarity) lets you explore a related example; it is not the production system or data.

## What this demonstrates

The system made it possible to retrieve visually similar catalog items through an API. The project was used to help customer support find alternatives for customers. I have not published measured effects on sales, response time, or retrieval quality, so those should not be inferred from this example.

The planned ability to search with new supplier images was outside the initial API scope.
