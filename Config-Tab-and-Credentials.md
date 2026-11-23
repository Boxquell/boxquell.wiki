# Config Tab and Credentials

The Config tab of a sandbox holds the settings and the keys of the software installed in it.

## Settings

Installed software can show its settings as fields. Next to them are the variables you set by hand, the same as `boxquell set mybox --env KEY=value`.

- Fields come from the software's recipe. Only variables the software documents are offered.
- A value you set is stored with the sandbox and exported in every session.
- An empty field removes the variable.
- Changes reach a running sandbox at once.
- Kinds of field: text, number, switch and choice.
- An agent whose recipe names the variable for its model (`model_env`) gets a field called Model. It is also in the sandbox's Agent tab.

```sh
boxquell set mybox --env NPM_CONFIG_REGISTRY=https://registry.npmjs.org
boxquell set mybox --env NPM_CONFIG_REGISTRY=     # remove it again
```

## Credentials

Software that needs a key shows a field for it on the same tab. The value is stored on your computer, as any other secret. The sandbox only sees a placeholder, and the real value is sent only to the hosts the credential is bound to. See [[Secrets]].

A recipe describes each credential with a label, a help text, a link to where you get the key, the hosts it may be sent to and the variables that hold the placeholder. The names `anthropic`, `claude-oauth`, `openai`, `openrouter` and `github` are built in.

> [!NOTE]
> A credential works where the software sends the variable's value in a request header to those hosts.

You can still manage secrets with `boxquell secret set|ls|rm|attach`. See [[Secrets]].

## For recipe authors

How a recipe describes its settings and credentials with `[[config]]` and `[[credential]]` is on [[Writing Recipes]].

Next: [[Secrets]] | [[Writing Recipes]] | [[Desktop App and Web UI]]
