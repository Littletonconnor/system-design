# Autocomplete

## Problem Statement

Design an autocomplete system that allows user to enter a search term into a text box, a list of search results appear in a popup and the user can select a result.

Some real life examples where you might have seen this component in action:

- Google's search bar on google.com where you see a list of primarily text-based suggestions.
- Facebooks search input where you see a list of rich results. The results can be friends, celebrities, groups, pages, etc.
- Youtube's search input where you see a list of rich results. The results are ranked in order by your popular recent searches.

## Requirements

### Functional

- What must the system do?

| #   | Requiement                                     |
| --- | ---------------------------------------------- |
| F1  | Returns suggestions matching user's prefix     |
| F2  | Rank by popularity (search frequency)          |
| F3  | Return top 10 results                          |
| F4  | Support fuzzy matching for typos (server-side) |
| F5  | Update suggestion rankings daily               |

### Non-Functional

- Availability, latency, scalability, consistency targets

| #   | Requiement                                            |
| --- | ----------------------------------------------------- |
| NF1 | Latency: < 200ms                                      |
| NF2 | Scale: 100M daily active users                        |
| NF3 | Availability: Graceful degradation with error message |

## Estimation

- Users, QPS, storage, bandwidth calculations

## High-Level Design

- System diagram
- Major components
- Read/write paths

## API Design

- Endpoints with request/response examples

## Detailed Design

- Data structures and algorithms
- Database schema
- Caching strategy
- Partitioning approach

## Trade-offs & Alternatives

- What we chose and why
- What we rejected and why

## Deep Dive Topics

- Problem-specific challenges
- Edge cases

## Resources

- Links to articles, videos, references
