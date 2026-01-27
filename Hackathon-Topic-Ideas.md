# Hackathon Topic Ideas

Bienvenue in Brussel! This page collects **topic ideas for the Modern Email Hackathon**.

All participants are invited to **add their own proposals** to this list.  During the hackathon, the ideas that receive the most interest and votes will be prioritized for focused discussion and hands-on exploration (and, where possible, implementation).

## SASL Mechanism for OpenID Connect (OIDC): Do we need this?

There is [RFC 6616](https://datatracker.ietf.org/doc/html/rfc6616), which standardizes a SASL mechanism for the *original* OpenID protocol. However, modern deployments have largely moved to **OpenID Connect (OIDC)**. Self-hosters and operators increasingly rely on centralized OIDC identity providers for authentication across services, including email. Today, this often means using the `OAUTHBEARER` SASL mechanism, which typically carries an **opaque access token**.

The downside:

* The token does not include identity information by default (it might be JWT but it is not guaranteed).
* Servers need to make an additional request to the OAuth **introspection endpoint** to determine *who* the authenticated user is.
* This adds latency, complexity, and operational coupling.

Questions to explore:

* Is `OAUTHBEARER` sufficient, or is it a poor fit for common email use cases?
* Would a dedicated SASL mechanism for OIDC (with well-defined identity claims) improve interoperability?
* How could such a mechanism balance privacy, security, and simplicity?

## Collaborative Spam Filtering

Brainstorming ideas for a **centralized or federated collaborative spam filtering system** for email servers. This proposal has two complementary parts:

### Part 1: Modern Fuzzy Hashing for Spam Detection

Implement collaborative spam detection using **modern fingerprinting and fuzzy hashing algorithms**, similar in spirit to Pyzor but updated with:

* Better resistance to trivial spam mutations
* More robust similarity detection
* Privacy-preserving submissions

### Part 2: Intent-Aware Machine Learning Model

Design a shared ML model that understands the **intent of an email** (e.g. promotional, phishing, transactional, personal) rather than relying mainly on word frequencies.

The idea is a model that:

* Is more expressive than linear or purely Bayesian approaches
* Is much faster and lighter than full LLMs
* Complements existing Bayes / logistic regression filters instead of replacing them
* Can be evaluated (relatively) efficiently on cheap hardware

Topics to explore:

* Model architectures that balance speed and semantic understanding
* Centralized vs federated learning approaches
* Privacy and abuse resistance
* Integration points with existing spam filtering pipelines

## Add Your Idea Below ⬇️


