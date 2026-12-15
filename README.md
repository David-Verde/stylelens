# StyleLens

[Install from Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=DavidVerde.stylelens)

StyleLens is a VS Code extension that helps developers investigate duplicated, unused and inline styles without leaving the editor. Start with a workspace analysis, then review the reported rules in the context of the source files. Check dynamically generated class names before removing any CSS.

![StyleLens workspace analysis](media/icons/stylelens.gif)

## How it works

[The extension entry point](src/extension.ts) registers the workspace analysis command. The [analyzer](src/analyzer/workspaceAnalyzer.ts) coordinates CSS analysis with parsers for JSX, Vue and Svelte. The [sidebar provider](src/providers/SidebarProvider.ts) presents results in the editor.

## Development

Use VS Code compatible with the manifest's ^1.102.0 engine range, Node.js and npm. In the repository root:

```sh
npm ci
npm run compile
npm run lint
```

Open the folder in VS Code and press F5 to launch an Extension Development Host. Open a small workspace with CSS and components, run the StyleLens analysis command from the Command Palette and inspect the sidebar. The command ID is `stylelens.analyzeWorkspaceStyles`. No external API key is required for local analysis.

## Testing

Compile before running the [VS Code test configuration](.vscode-test.mjs). With a graphical environment and the test CLI installed, run `npx --no-install vscode-test`. The included [sample test](src/test/extension.test.ts) checks an array operation, not analyzer behavior. The package's npm test script references a separate out/test/runTest.js runner that is absent from the source tree.

For manual checks, compare a component that uses a CSS class with a second copy where the class is removed. Repeat with an inline style and with two identical rules. Record the input files and findings when reporting parser issues.
