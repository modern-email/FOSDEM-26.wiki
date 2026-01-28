Bienvenue in Brussel! This page collects **topic ideas for the Modern Email Hackathon**.

All participants are invited to **add their own proposals** to this list.  During the hackathon, the ideas that receive the most interest and votes will be prioritized for focused discussion and hands-on exploration (and, where possible, implementation).

# OIDC SASL Mechanism: Do we need this?

There is [RFC 6616](https://datatracker.ietf.org/doc/html/rfc6616), which standardizes a SASL mechanism for the *original* OpenID protocol. However, modern deployments have largely moved to **OpenID Connect (OIDC)**. Self-hosters and operators increasingly rely on centralized OIDC identity providers for authentication across services, including email. Today, this often means using the `OAUTHBEARER` SASL mechanism, which typically carries an **opaque access token**.

The downside:

* The token does not include identity information by default (it might be JWT but it is not guaranteed).
* Servers need to make an additional request to the OAuth **introspection endpoint** to determine *who* the authenticated user is.
* This adds latency, complexity, and operational coupling.

Questions to explore:

* Is `OAUTHBEARER` sufficient, or is it a poor fit for common email use cases?
* Would a dedicated SASL mechanism for OIDC (with well-defined identity claims) improve interoperability?
* How could such a mechanism balance privacy, security, and simplicity?

# Collaborative Spam Filtering

Brainstorming ideas for a **centralized or federated collaborative spam filtering system** for email servers. This proposal has two complementary parts:

## Part 1: Modern Fuzzy Hashing for Spam Detection

Implement collaborative spam detection using **modern fingerprinting and fuzzy hashing algorithms**, similar in spirit to Pyzor but updated with:

* Better resistance to trivial spam mutations
* More robust similarity detection
* Privacy-preserving submissions

## Part 2: Intent-Aware Machine Learning Model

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


# Structured email (SML) responses

[Intro SML](https://structured.email)

## Data format for answers/replies

E.g. poll, meeting time poll, and similar use cases.

With SML, we can send data as part of the email. But we don't want to send an email for every reply of a poll, and every revision of it. So, we can use an [HTTP REST server](https://github.com/mustang-im/sml-http/). The original sender (organizer) of the poll sends the SML JSON for the poll by email, but also uploads the same JSON as file to an HTTP REST server, and gets a URL back. The URL is then included as update URL in the SML sent in the email. The recipients can pull updates from that URL, e.g. when the email is being opened, or when the user interacts with the poll.

The answers can also be posted via HTTP PUT. The PUT URL itself acts as password and is world-writable to everybody who has the URL. The sender creates a different URL for each recipient, and sends a different variant of the email to each recipient, so each person sees only "his" HTTP PUT URL, and the generic update pull/GET URL. There is a special "directory" URL that you can HTTP GET and you get an array or map of all the JSON files below, which allows to get all updates from everybody in a single HTTP GET. That includes the JSON that each participant uploaded. So, you get original SML JSON + one SML JSON per participant.

Now, the question is? How do we merge them. Options:
1. Mail client treats them as separate JSON sniplets, and "knows" in the usecase logic where the answers belong and how to interpret them.
2. SML schema logic. In the SML schema for a given use case, there is a property somewhere in the object structure which holds the answers. The sender puts placeholders for each recipient in the original SML, and marks each of the placeholders with metadata, so that the client knows a) where the answer goes and b) which of the placeholders is intended for the recipient. Nonetheless, the answers are posted (in the wire format) as separate files (or in the top-level JSON array or map), and some generic code in the mail client puts them back into their place, as marked by the placeholders and their meta data. This would be done in a generic way, not in the custom code for each use case.
3. Server merges. Similar to option 2, but the merging is done on the server side. (Not recommended - I prefer simple stupid servers, only slightly smarter than S3 or WebDAV.)

## Data format for answers, via email

If for the use case it makes sense to answer by email, not HTTP, how do we structure the JSON? Same question as previous for HTTP.

## Where to define the new schemas

For many use cases, we need schemas that are not yet defined by [schema.org](https://schema.org)

Options:
1. Do we try to work with schema.org ? What if they don't accept our changes? Or they are too slow?
2. Do we make our own registry and namespace? (Avoids problems in 1., but creates project overhead, and 2 namespaces.)
3. Do we make our own schemas and mark it as "https://schema.org", even though it wasn't (yet) defined there?

# Groups and projects

## Idea
Office workers work with people, but usually in groups, and in projects. They have objectives (= projects), and work with other people - internally and externally - (= a group) on these projects. If we bring these concepts to the forefront of the software, we can improve people's workflows and efficiency. For example, we can create folders or virtual folders for each project, so that the user can easily find emails related to that project.

## Current situation

In email, these "groups" are usually just a list of email recipients (`To`s/`CC`s). In some cases mailling lists, but that's rather rare.

However, the group communicates about a project in email, in chat (at least internally), via files, and in meetings, and often also in job-specific apps (CRM, database, etc.). All these are currently mostly separate. This leads to cognitive load and stress for office workers ("busy work").

Microsoft Teams tries to unify chat and files (Sharepoint), but doesn't do a great job in the UI, and email is still separate.

## Advantage

* The user can navigate from the email to the files to the chat of the same project, without having to re-find the project every time.
* Keeps things tidy: All files related to this project will be in the same folder on the file share, and everybody has access. It will be easy to find these files.
* The group and/or project also needs to exist in those other apps (chat and file share), and the list of people who have access (the group) should be the same for all apps, otherwise there's constant manual maintenance or friction when somebody doesn't have access.
* It also allows to tighten up access: When emailing files, we don't have to include a world-readable link to a file, but can restrict access to those people in the group for the project.

## Challenges to solve

1. Assuming the user selects a group as recipient in the UI, how do we express that group in the email?
   * Option 1: Group addresses [RFC 2822 A.1.3](https://datatracker.ietf.org/doc/html/rfc2822#appendix-A.1.3) - Do email clients support that or choke on it?
   * Option 2: New header `Groups:`, working like `To:` - would work only for supporting email clients
2. Assuming the user selects a project in the UI, how do we express the "Project" in the email?
   * Option 1: New header `Project: Traffic light rehaul <lights-rehaul@projects.example.com>`, same syntax as `To:`
3. How do we express the projects and groups in file sharing (OpenCloud, NextCloud)? We need to:
   1. Create a folder for each project. Where?
   2. Add meta-data to the folder, so mark it as the root folder for that project "Traffic light rehaul <lights-rehaul@projects.example.com>"
   3. Create a group in the user management, and add the same people as in the emails (internal and external), and grant that group access to the folder created above.
4. In XMPP and matrix, need to create a chat room, and add the same people as members there. Add meta-data that it belongs to this project, so that the client can discover this chat room (or rooms) for a given project. This is then similar to Teams "channels" (chat rooms, multiple) belonging to a "team" (group people).

# JMAP Contacts

(minor/short, details can be on mailing list)

Missing properties:
* Chat accounts of contact (chat system, and user ID, e.g. "xmmp" + "ben@jabber.example.com" or "matrix" + "@benbu:matrix.org" or "whatsapp" + "+1-650-555-1234")
* Group memberships
* PGP and S/MIME keys, their origin/trust-level etc.

# Add Your Idea Below ⬇️

