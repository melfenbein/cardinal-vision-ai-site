# Cardinal Vision AI — Vercel deployable site v3

This is the most ready-to-publish version.

## Already updated
- Transparent logo included in `/public/cardinal_logo_transparent.png`
- Site branding updated to **Cardinal Vision AI**
- Vercel-ready Next.js structure
- `vercel.json` included

## Fastest publish path
1. Unzip this folder.
2. Upload all files to a new GitHub repo.
3. In Vercel, click **Add New Project** and import that repo.
4. Click **Deploy**.
5. In Vercel project settings, add your custom domain: `cardinalvision.ai`
6. At your registrar, point DNS to the Vercel records shown.
7. Replace the placeholder form action in `app/page.tsx` when ready.

## Local run
```bash
npm install
npm run dev
```

## Only real remaining manual items
- GitHub upload
- Vercel import
- Domain DNS connection
- Real form endpoint