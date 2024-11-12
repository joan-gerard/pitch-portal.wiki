## Overview
This TypeScript file (queries.ts) contains a collection of predefined Sanity.io GROQ queries used for fetching data from a Sanity content database, specifically focused on startup-related content.
## Query Definitions
### STARTUPS_QUERY
A query that fetches a list of startup documents with optional search functionality.
Features:
- Filters for documents of type "startup" with defined slugs
- Includes search functionality across title, category, and author name
- Orders results by creation date (descending)
- Returns essential startup information including author details

```javascript
export const STARTUPS_QUERY = defineQuery(`
    *[_type == "startup" && defined(slug.current) && !defined($search) 
    
    || title match $search 
    || category match $search 
    || author-> name match $search] 
    
    | order(_createdAt desc) {
        _id, 
        title,
        slug,
        _createdAt,
        views,
        description,
        category,
        image,
        author -> {
            _id, name, image, bio
        }
}`);

```
### STARTUP_BY_ID_QUERY
Retrieves a single startup document by its ID.
Returns:
- Basic startup information
- Author details
- Startup pitch
- View count
```javascript
export const STARTUP_BY_ID_QUERY = defineQuery(`
    *[_type == "startup" && _id == $id][0] {
        _id,
        title,
        slug,
        _createdAt, 
        author -> {
            _id, name, username, image, bio
        },
        views,
        description,
        category,
        image,
        pitch
}`);
```
### STARTUPS_BY_AUTHOR_QUERY
Fetches all startups associated with a specific author.
- Input Parameters: authorId
- Returns: Array of startup objects by the specified author
- Notable Features: Orders results by creation date (descending)
```javascript
export const STARTUPS_BY_AUTHOR_QUERY = defineQuery(`
    *[_type == "startup" && author -> _id == $authorId]
    
    | order(_createdAt desc) {
        _id,
        title,
        slug,
        _createdAt, 
        author -> {
            _id, name, username, image, bio
        },
        views,
        description,
        category,
        image,
        pitch
}`);

```
### STARTUP_VIEWS_QUERY
A lightweight query that fetches only the ID and view count for a specific startup.
```javascript
export const STARTUP_VIEWS_QUERY = defineQuery(`
    *[_type == "startup" && _id == $id][0] {
        _id, views
}`)
```
### AUTHOR_BY_GITHUB_ID_QUERY
Retrieves author information using their GitHub ID.
Returns:
- Author's basic information
- Social details
- Biography
```javascript
export const AUTHOR_BY_GITHUB_ID_QUERY = defineQuery(`
    *[_type == "author" && id == $id][0] {
        _id,
        id,
        name,
        username,
        email,
        image,
        bio
}`)
```
## Usage
These queries are designed to be used with the next-sanity package, which provides type-safe query execution in Next.js applications. Each query is exported as a constant and can be imported where needed.
## Technical Details
- File Location: sanity/lib/queries.ts
- Dependencies: next-sanity
- Query Language: GROQ (Graph-Relational Object Queries)
- Type: TypeScript module
## Best Practices
- Queries are defined using defineQuery for type safety
- Consistent structure for related data fetching
- Efficient querying by only requesting needed fields
- Proper relationship handling using the -> operator for references