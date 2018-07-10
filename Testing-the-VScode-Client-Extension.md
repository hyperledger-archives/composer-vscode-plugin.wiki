VScode Extension - Client Code


The base for the VScode extension is created using a yeoman generator. The following code is boilerplate code. All code that extends this, or differs from this, should be prioritised in testing. 


```
'use strict';
// The module 'vscode' contains the VS Code extensibility API
// Import the module and reference it with the alias vscode in your code below
import * as vscode from 'vscode';

// this method is called when your extension is activated
// your extension is activated the very first time the command is executed
export function activate(context: vscode.ExtensionContext) {

    // Use the console to output diagnostic information (console.log) and errors (console.error)
    // This line of code will only be executed once when your extension is activated
    console.log('Congratulations, your extension "plate" is now active!');

    // The command has been defined in the package.json file
    // Now provide the implementation of the command with  registerCommand
    // The commandId parameter must match the command field in package.json
    let disposable = vscode.commands.registerCommand('extension.sayHello', () => {
        // The code you place here will be executed every time your command is executed

        // Display a message box to the user
        vscode.window.showInformationMessage('Hello World!');
    });

    context.subscriptions.push(disposable);
}

// this method is called when your extension is deactivated
export function deactivate() {
}
```


In the above code, we can see the use of disposables. These are objects which hold and release resources when the client is activated and deactivated. The client for the composer extension has three. 


The first disposable creates the language client and starts it. 

```
// Create the language client and start the client.
  client = new LanguageClient('Hyperledger Composer', serverOptions, clientOptions);
  const disposable = client.start();
  client.onReady().then(() => {
    // Push the disposable to the context's subscriptions so that the
    // client can be deactivated on extension deactivation
    context.subscriptions.push(disposable);
```

  The second handles window detection. This checks that the active code window is related to composer, CTO ACL or QRY, so that we can apply the extension to these files and not others.
 
 ```  
const disposable2 = window.onDidChangeActiveTextEditor((editor) => {
      if (!editor) {
        return;
      }

      // make sure it is one of the languages we care about
      if ((editor.document.languageId !== 'composer') &&
        (editor.document.languageId !== 'composer-acl') &&
        (editor.document.languageId !== 'composer-qry')) {
        return;
      }

      // For now, force an update when the editor is changed and a new one is selected.
      // This allows us to update properly in the event of referential integrity changes between files.
      const params = client.code2ProtocolConverter.asChangeTextDocumentParams(editor.document);
      const notification: NotificationType<any, 1> = new NotificationType('textDocument/didChange');
      client.sendNotification(notification, params);
    });
    context.subscriptions.push(disposable2);
```

The third checks if any changes have been made to the settings   

# ```
const disposable3 = workspace.onDidChangeConfiguration((params) => {
    // console.log(`CLIENT onDidChangeConfiguration ${JSON.stringify(params)}`); //debug
    // let conf = workspace.getConfiguration();
  });
  context.subscriptions.push(disposable3);
```

Additionally, there is a section within the client code that handles the generation of UML diagrams from the model file. 
This code is wrapped within one main function, and needs to be refactored before unit tests are written. 

``` 
/**
 * Client handler for 'composer.generateUML' Command
 * @param {string} docContent - info passed from server - UML text as a string
 * @param {string} originatingFileName - name of the cto file command was activated on as passed to server
 *        note that this can be undefined if the command was activated by a keyboard shortcut!
 */
async function handleGenerateUml(docContent: string, originatingFileName: string) {
  // if the diagram was created with a keyboard shortcut, the server does not get the doc name passed in
  // so get the name here, if the active doc is a .cto file.
  const currentEditor = window.activeTextEditor;
  let targetViewColumn;
  if (currentEditor) {
    // console.log("CLIENT current active editor: " + currentEditor.document.uri);
    const activeUri = currentEditor.document.uri.toString();
    if (!originatingFileName || originatingFileName.length === 0) {
      // let activeUri = currentEditor.document.uri.toString();
      if (activeUri.endsWith('.cto')) {
        originatingFileName = activeUri;
      }
    }
    // always get the view column if we can
    if (originatingFileName === activeUri) {
      targetViewColumn = currentEditor.viewColumn;
    }
  }

  // get config info we need to set flags
  const allConfig = workspace.getConfiguration();
  const keepSrcFileOpen = allConfig.get('composer.UML.keepSourceFileOpen');
  let autoShowDiagam = allConfig.get('composer.UML.autoShowDiagam');
  const diagramTheme = allConfig.get('composer.UML.diagramTheme');

  // if we are to try and show the diagram, we need the plantUML extention installed.
  if (autoShowDiagam) {
    // detect install of plantUML extention.
    const ext = extensions.getExtension('jebbs.plantuml');
    if (!ext) {
      await window.showErrorMessage("The 'jebbs.plantuml' extention must be installed and configured to view the UML diagram.");
      // TODO auto install extension.
      /*await window.showErrorMessage("The 'plantuml' extention must be installed and configured. Install?",
        {
          title: "Install",
          action: "install",
        }).then(handleInstallResponse);
      */
      // turn off diagram drawing as we do not have the extention installed
      autoShowDiagam = false;
    } else {
      // we have the extention, turn off auto updating
      // console.log("Client: plantuml ext-path: " + ext.extensionPath); //debug
      const fileType = allConfig.get('plantuml.previewFileType');
      const autoUpdate = allConfig.get('plantuml.previewAutoUpdate');
      if (autoUpdate || (fileType !== 'svg')) {
        // force plantUML to turn off autoUpdate as it causes problems when other files are changed
        // also set fileType to 'svg' as the default 'png' drops the RHS of wide diagrams.

        // Note these changes make persisted changes to the users settings.
        // TODO - is there a temporary way instead?
        allConfig.update('plantuml.previewAutoUpdate', false, ConfigurationTarget.Global);
        allConfig.update('plantuml.previewFileType', 'svg', ConfigurationTarget.Global);

        if (diagramTheme === 'blue') {
          // currently, the include of styles is broken in plantuml plugin - issue #110
          // so this is patched in server.ts and this code is not needed until the issue is fixed
          // allConfig.update('plantuml.includes',['styles/blue'], ConfigurationTarget.Global);
        }
      }

    }
  }

  // construct temp file name
  const fileName = os.tmpdir() + path.sep + 'composer.puml';
  const umlDocUri = Uri.file(fileName);

  // make sure file exists - needed as a workaround to vscode issue #29156
  if (!fs.existsSync(fileName)) {
    fs.writeFileSync(fileName, '');
  }

  // open file - contents will always be replaced later on.
  const document = await workspace.openTextDocument(umlDocUri);

  // show doc to the user
  const options: TextDocumentShowOptions = {
    preserveFocus: false,
    preview: true,
    viewColumn: ViewColumn.One
  };
  const textEditor = await window.showTextDocument(document, options);
  return await textEditor.edit(async (editBuilder) => {
    // edit doc to replace all doc content with new PlantUML syntax
    const lastLineLength = document.lineAt(document.lineCount - 1).text.length;
    editBuilder.replace(new Range(new Position(0, 0), new Position(textEditor.document.lineCount - 1, lastLineLength)), docContent);
  }).then(async (editApplied) => {

    if (!editApplied) {
      console.log('Client could not apply edit');
      return;
    }

    // save the file whilst it's the active one
    const saved = await document.save();
    if (!saved) {
      console.log('Client could not save doc: ' + umlDocUri.toString());
    }

    let result;
    if (autoShowDiagam) {
      try {
        result = await commands.executeCommand('plantuml.preview');
      } catch (ex) {
        console.log('CLIENT error: ' + ex);
        return await window.showErrorMessage('' + ex);
      }
    }
    if (result !== undefined) {
      // console.log("Client preview returned: " + result); //debug
    }

    // check for option to close the composer.puml file
    if (!keepSrcFileOpen) {
      // make sure we are closing the correct window, just in case
      if (window.activeTextEditor) {
        if (window.activeTextEditor.document.uri.toString() === umlDocUri.toString()) {
          // console.log("CLIENT closing: " + window.activeTextEditor.document.uri)
          // Note that this can still go wrong sometimes and close the wrong window,
          // looks like a missing .then() in plantuml.
          await commands.executeCommand('workbench.action.closeActiveEditor');
        } else {
          console.log('CLIENT: could not close ActiveTextEditor: wrong URI: ' + window.activeTextEditor.document.uri.toString() + ' : ' + umlDocUri.toString());
        }
      } else {
        // console.log("CLIENT: could not close window - no ActiveTextEditor");
      }
    } else {
      // move cursor to top in composer.puml file to clear the selection of the whole doc
      // that is present by default (as we replaced all the text in the doc).
      await commands.executeCommand('cursorTop');
    }

    // reset the correct cto editor as active if we are showing the diagram
    // otherwise let the composer.puml file have focus
    if (autoShowDiagam) {
      // Note that the visibleTextEditors list is the nost accurate as it contains
      // the correct view column. However, we're not always present in this list
      // and I'm not sure why, but we always seem to be in the textDocuments
      // list so we try both.
      for (const editor of window.visibleTextEditors) {
        // console.log("CLIENT visible editor: " + editor.document.uri.toString());
        if (editor.document.uri.toString() === originatingFileName) {
          await window.showTextDocument(editor.document, editor.viewColumn);
          return;
        }
      }

      for (const editor of workspace.textDocuments) {
        // console.log("CLIENT visible TEXTdOC: " + editor.uri.toString());
        if (editor.uri.toString() === originatingFileName) {
          // note that targetViewColumn may be undefined, but that's OK - it will default to ViewColumn.One
          await window.showTextDocument(editor, targetViewColumn);
          return;
        }
      }
    }

    // Note, if we ever find ourselves here and keepSrcFileOpen is false,
    // then callimg navigateBack 3 times does seem to work to reset the cto editor,
    // but that feels too hacky for now...
    // return await commands.executeCommand('workbench.action.navigateBack')
  });
}
```