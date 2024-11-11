# client.ts - Sanity Client Configuration
## Overview
The `client.ts` file, located in the sanity/lib directory, is responsible for configuring and initializing the Sanity.io client for a Next.js application. This client enables communication between the application and the Sanity Content Management System (CMS).
## Configuration Details
The file exports a configured Sanity client instance using the following components:
`createClient`: A function imported from `next-sanity` that creates a new Sanity client instance
Configuration Parameters:
`projectId`: Unique identifier for the Sanity project
`dataset`: Name of the dataset to connect to (e.g., "production", "development")
`apiVersion`: Version of the Sanity API to use
`useCdn`: Boolean flag to enable/disable Content Delivery Network (CDN) usage
## Usage Notes
The `useCdn` parameter is set to `true` by default, which is optimal for production environments. However, it should be set to false in the following scenarios:
- When statically generating pages
- When using Incremental Static Regeneration (ISR)
- When using tag-based revalidation