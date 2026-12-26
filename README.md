# A portfolio you can ask questions

**Ask “What have you built with TypeScript?” and the conversation can show the projects themselves.**

This experiment adds a conversational way to browse Donal O’Callaghan’s portfolio. The same project records drive the page and the cards shown in chat.

## Try it

Open **Ask about my work** and ask about Irish maps, TypeScript or Ireland Pulse. When the assistant requests a project search, the server matches a keyword against titles, descriptions, labels and technologies. The chat renders the matching cards or an explicit empty result.

## How the cards get there

- [Project catalogue](src/lib/data.ts) holds the material available to the search.
- [Chat route](src/app/api/chat/route.ts) streams the model response and runs the catalogue search.
- [Chat panel](src/components/chat-panel.tsx) turns the returned records into project cards.

## Local development

Use Node.js and npm. Run `npm ci` and `npm run dev`, then open [localhost](http://localhost:3000). Run `npm run build` for the production build.

The chat calls Amazon Bedrock. It needs server-side AWS credentials with access to the configured model. The route reads `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_REGION` (default `us-east-1`). Keep credentials out of the repository. Model calls may incur charges.
