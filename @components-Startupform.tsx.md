## StartupForm Component
The `StartupForm` is a React component that implements a form for submitting startup pitches. It's built using Next.js and includes markdown editing capabilities.
## Overview
Located in `components/StartupForm.tsx`, this component provides a comprehensive form interface for users to submit details about their startup ideas, including title, description, category, image URL, and a detailed pitch using a markdown editor.
## Features
- Form Validation: Uses Zod schema validation to ensure data integrity
- Markdown Support: Integrates @uiw/react-md-editor for rich text pitch editing
- Error Handling: Provides visual feedback for validation errors
- Loading States: Shows submission status with disabled states
- Toast Notifications: Displays success/error messages using a toast system
## Technical Details
### State Management
- Uses React's useState for local state management
- Implements useActionState for form submission handling
- Manages form errors through a dedicated errors state object
### Key Components
1. Input Fields:
- Title
- Description (textarea)
- Category
- Image URL
- Pitch (markdown editor)
2. UI Components:
- Custom Input components
- Textarea component
- Button component
- MDEditor for markdown editing
### Form Submission
1. The form submission process:
2. Collects form data
3. Validates using Zod schema
4. Calls createStartup action
5. Handles success/error responses
6. Redirects to startup page on success
## Styling
The component uses custom CSS classes with the prefix startup-form_ for styling different elements:
- `startup-form`: Main container
- `startup-form_label`: Form labels
- `startup-form_input`: Input fields
- `startup-form_textarea`: Textarea field
- `startup-form_error`: Error messages
- `startup-form_btn`: Submit button
## Dependencies
- @uiw/react-md-editor: Markdown editor component
- zod: Schema validation
- lucide-react: Icon components
- next/navigation: Next.js routing
- Custom UI components from local /ui directory
## Error Handling
The component handles two types of errors:
1. Validation Errors: Using Zod for form field validation
2. Runtime Errors: Unexpected errors during form submission
Both error types trigger toast notifications and display appropriate user feedback.