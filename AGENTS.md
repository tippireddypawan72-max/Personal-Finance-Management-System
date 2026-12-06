<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Keep private finance pages under the Cloud authenticated layout and enforce ownership with RLS so accounts never share financial records.
- Store display names in signup-triggered profiles and finance records in Cloud tables; do not import anonymous browser data into an account automatically.
- Maintain one root auth-state subscriber and clear the query cache before sign-out to avoid restoring private data.
