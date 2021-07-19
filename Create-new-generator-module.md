## Information
New generators for poST core implements as a separate module plugin and is automatically loaded by the core.\
There is no need to edit the core source code. Just implement a new module with the necessary dependencies.\
New models are implemented using the [Xtend](https://www.eclipse.org/xtend/) language and [Xtext](https://www.eclipse.org/Xtext/) framework.\
The source code of the module is stored in the Eclipse Workspace, separately from the poST core source code. So you can use GIT in the Eclipse Workspace to save only the source code of the module, without core.

## Create new generator module plugin
1. Create new empty Eclipse Workspace
2. Import / Update poST core project (see [Import and Update poST core project in the Eclipse IDE from remote repository](https://github.com/v-bashev/post_core/wiki/Import-and-Update-poST-core-project-in-the-Eclipse-IDE-from-remote-repository))
3. Open: "File" -> "New" -> "Project..." -> "Plug-in Development" -> "Plug-in Project"
4. Enter "Project name" (Recommendation to start with `su.nsk.iae.post.<your package name>`)
5. Click "Next"
6. Enter "Version", "Name", "Vendor" (For example `Institute of Automation and Electrometry SB RAS`)
7. In "Execution Environment" select `JavaSE-11`
8. Uncheck all "Options"
9. Click "Finish"
10. Right-click on the created project -> "New":\
    10.1. Create new Folder with name `xtend-gen`\
    10.2. Create new File with name `plugin.xml` (If it is not created automatically)
11. Create new package in `src` folder (Recommendation to start package name with `su.nsk.iae.post.<your package name>`)
12. Create new Xtend Class in the created package and implement it from `IPoSTGenerator`. This is your Start point. Implement 4 methods:\
    12.1. `override setModel(Model model)` — parse input language Model (For example: extract all programs, fbs and configuration)\
    12.2. `override beforeGenerate(Resource input, IFileSystemAccess2 fsa, IGeneratorContext context)` — prepare before generation\
    12.3. `override doGenerate(Resource input, IFileSystemAccess2 fsa, IGeneratorContext context)` — do generation\
    12.4. `override afterGenerate(Resource input, IFileSystemAccess2 fsa, IGeneratorContext context)` — release any data after generation
13. Open "META-INF" -> `MANIFEST.MF` source code file:\
    13.1. Find line with `Bundle-SymbolicName: su.nsk.iae.post.generator.<your package name>` and add `; singleton:=true`. To make it look like:
	```MF
	Bundle-SymbolicName: su.nsk.iae.post.generator.<your package name>; singleton:=true
	```
    13.2. Add the following lines to the end of the file:
	```MF
	Export-Package: su.nsk.iae.post.generator.<your package name>
	Bundle-ActivationPolicy: lazy
	Require-Bundle: org.eclipse.xtext,
	 org.eclipse.xtext.xbase,
	 su.nsk.iae.post
	```
14. Open `plugin.xml` source code file and enter:
	```XML
	<plugin>
		<extension
			name="<Name of your module>"
			point="su.nsk.iae.post.post_extension">
			<client
				class="<Path to created Xtend Class (Start point)"></client>
		</extension>
	</plugin>
	```
15. Done