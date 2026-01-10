# Wikipedia Search Engine - IR Final Project

This repository contains the frontend implementation for a search engine based on English Wikipedia.


Project Structure

search_frontend.py: The main Flask application containing the search logic (BM25) and GCP integration.


Implementation Details

Ranking: We implemented BM25 ranking on the article bodies.


Data: Indices are stored in a Google Cloud Storage bucket and loaded at runtime.


Optimization: Includes a custom module fix to handle InvertedIndex unpickling in the GCP environment.


Students

agam cohen 215344748

ido green
