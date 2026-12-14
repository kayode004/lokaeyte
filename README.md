# LOKAEYTE website (static)

Plain static site: `index.html` only. No build step, no npm, no Node.

## Deploy on Vercel
1. Unzip, so that `index.html` and `vercel.json` sit at the ROOT of the project (not inside another folder).
2. Upload/push these files to a Vercel project.
3. In Project Settings > General, Framework Preset = "Other", and leave Build Command, Install Command empty (or Override OFF). Root Directory = blank.
4. Deploy.

CLI alternative: `npx vercel --prod` inside this folder.
