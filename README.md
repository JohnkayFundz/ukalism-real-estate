# Ukalism Properties & Autos

A React + Vite property and vehicle discovery experience for Ukalism Properties & Autos.

## Product overview

The public experience presents selected property opportunities and vehicle listings, with location and category filters, listing details, image galleries, and direct enquiry actions. Property and vehicle records are read from the project's configured Supabase data source.

## Application routes

- `/` — property discovery and enquiry experience
- `/autos` — vehicle listings
- `/admin` — administration dashboard
- `/admin/properties` — property management
- `/admin/autos` — vehicle management

The availability of administrative routes does not replace server-side authorization. Keep Supabase Row Level Security and role checks enabled for every privileged operation.

## Technology

- React 19
- Vite 8
- Supabase JavaScript client
- Lucide icons
- Responsive CSS

## Local development

Requirements: Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
npm run lint
npm run build
npm run preview
```

## Configuration and security

Configure the Supabase project URL and publishable/anonymous key using the environment variables expected by `src/lib/supabase`. Never commit service-role keys or other privileged credentials.

Before production changes, verify:

- Supabase Row Level Security policies for properties and vehicles.
- Admin authorization for all create, update, and delete operations.
- Public listing queries expose only approved public records.
- Enquiry contact details and business identity are correct.
- Demo records are clearly identified and are not presented as verified offers.

## Quality checklist

- Test the public property and vehicle routes on mobile and desktop.
- Check listing filters, image galleries, empty states, and enquiry links.
- Confirm missing images and Supabase errors produce useful fallback states.
- Run lint and production build before deployment.

## Project status

This repository contains a working application codebase. Feature availability and listing accuracy depend on the connected Supabase project and its data; verify the live environment before representing any listing as currently available.
