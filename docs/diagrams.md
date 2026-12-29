# Diagrams

https://www.devconsole.org/diagrams

Draw flowcharts, architecture, UML, database (ERD), BPMN and network diagrams in your browser. Import Mermaid, SQL or draw.io, share a link, and download SVG or PNG. It's free and needs no account. [Docs hub](index.md)

- [Draw a diagram](#draw-a-diagram)
- [Shapes](#shapes)
- [Connectors](#connectors)
- [Templates](#templates)
- [AWS and Azure icons](#aws-and-azure-icons)
- [Your own icons](#your-own-icons)
- [Import](#import)
- [Save and download](#save-and-download)
- [Share a diagram](#share-a-diagram)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Privacy](#privacy)
- [From your AI assistant](#from-your-ai-assistant)
- [Troubleshooting](#troubleshooting)

## Draw a diagram

1. Open https://www.devconsole.org/diagrams.
2. Click a shape, or drag it onto the canvas.
3. Drag from a dot on one shape to a dot on another to connect them.
4. Double-click a shape to rename it. Select a shape or connector to label it, change a shape's colour or change how a line looks.

Drag a selected shape's corners to resize it. Shapes snap to a grid. The full screen button gives the editor the whole window; press Esc to go back.

## Shapes

| Set | Shapes |
|---|---|
| Flowchart | Process, start or end, decision, input or output, document |
| Architecture | Service, database, queue, cloud, user, group or zone |
| UML | Class, interface, component, package, use case |
| ERD | Table |
| BPMN | Start, intermediate and end events, task, subprocess, exclusive and parallel gateways, swimlane |
| Network | Server, router, switch, firewall, load balancer, computer, phone |
| Cloud | Virtual machine, container, function, storage, API gateway, CDN (generic shapes) |
| Other | Note, text |

In a class, interface or table shape the first line is the title, each further line is a row, and a line of dashes draws a divider. Press Ctrl/Cmd + Enter to finish editing one, because Enter starts a new row.

A swimlane or zone takes the shapes inside it along when you move it.

## Connectors

A line can be solid or dashed, with one of these ends:

- one arrow, two arrows or no arrows;
- UML inheritance, aggregation or composition;
- database one to one, one to many or many to many.

## Templates

**New from…** has a blank diagram and these templates: web app architecture, approval flowchart, microservices and API flow, database tables (ERD), UML class diagram, BPMN process with swimlanes, and office network. A template replaces what is on the canvas; **Undo** brings it back.

## AWS and Azure icons

The official AWS and Azure architecture icons are built in, under **AWS icons** and **Azure icons**. Search by name or pick a category, then click or drag an icon onto the canvas. It's labelled with the product's name.

The files are the owners' own, unchanged. Use them to draw architectures, keep the product's name nearby and don't use one to stand for your own product. Each set links to its owner's terms.

AWS, Amazon Web Services, Microsoft, Azure, Google and Google Cloud are trademarks of their owners, who don't sponsor or endorse DevConsole.

## Your own icons

**My icons** takes SVG or PNG files of your own. They're kept in your browser, and you can remove any of them again.

Google Cloud's icons aren't built in. Download the official set from https://cloud.google.com/icons and add the files you want.

| Limit | Value |
|---|---|
| Size of one icon file | 100 KB |
| Icons kept | 300, with a limit on their total size |

## Import

**Import** turns text you paste, or a file you choose, into shapes you can edit.

| You can import | What you get |
|---|---|
| Mermaid flowchart, ER diagram or class diagram | Shapes and connectors, laid out for you |
| SQL `CREATE TABLE` statements | A table shape with its columns for each statement, joined by foreign keys |
| A draw.io file | Its first page. Vendor cloud icons come in as plain boxes |
| A saved DevConsole diagram file | The diagram as you saved it |

For example, paste this:

```text
flowchart LR
  app[Web app] --> api{{API}}
  api --> db[(Database)]
```

An import replaces what is on the canvas, and **Undo** brings it back. Other Mermaid types, such as sequence diagrams, aren't read yet. A file can be up to 2 MB, and Mermaid or SQL can draw up to 500 shapes.

## Save and download

| Button | What you get |
|---|---|
| **SVG** | A sharp image for documents and slides |
| **PNG** | An ordinary picture |
| **Save** | A diagram file that **Open** brings back for editing |

The diagram on the canvas is also kept in your browser, so it's there when you come back. Only that one is kept, so use **Save** to keep others.

## Share a diagram

**Share** copies a link that holds the whole diagram after the `#`, so nothing is uploaded. Opening it asks before it replaces a diagram you already have.

Whoever opens the link gets their own copy. Their changes don't come back to you, and you can't work on one diagram together at the same time. Anyone with the link can read the diagram, so check its labels for passwords and internal names before you send it. A very large diagram makes a long link, which some chat apps cut short; send the saved file instead.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl/Cmd + Z | Undo |
| Ctrl/Cmd + Shift + Z | Redo |
| Ctrl/Cmd + D | Duplicate the selected shapes |
| Delete or Backspace | Remove what's selected |
| Shift + drag | Select several shapes |
| Esc | Leave full screen |

## Privacy

Your diagram and your own icons stay in your browser. Imports are read there, and images and files are made there. Clearing DevConsole's site data removes them. A diagram that uses icons carries those pictures in its saved file, images and share link.

## From your AI assistant

Connect an assistant to the [MCP server](mcp-server.md) and ask for a diagram, for example "Draw our checkout flow as a DevConsole diagram". The `open_in_diagram_editor` tool gives you a link that opens it in the editor. The assistant writes it as Mermaid (flowchart, ER or class diagram) or SQL `CREATE TABLE` statements.

## Troubleshooting

| Problem | What to try |
|---|---|
| "This wasn't recognised" on import | Import reads Mermaid flowcharts, ER and class diagrams, SQL `CREATE TABLE`, draw.io and DevConsole diagram files |
| An icon file isn't added | It has to be an SVG or PNG under 100 KB that the browser can draw |
| The PNG download fails | Download the SVG instead |
| My diagram is gone | It's kept in one browser only. Private windows, another browser or clearing site data start empty |
