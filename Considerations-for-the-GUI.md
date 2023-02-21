Beyond the menus, most commands are available with shortcuts and on a toolbar.

### Menus

* Use as few menus as possible. The functions should be behind only a few menus.
* The menus follow the process of the analyses: `Data` – data handling (including items usually included in Files menu), `Analyses` - well, analyses, and `Results` – output handling. There is a final menu, called `CogStat` (in other software packages, this menu is called Help, including several non-help related items) with items relevant to the software in general.
    * This arrangement may be unusual for new users, but this is a more coherent grouping of software functions compared to traditional arrangements.
* The `Analysis` menu includes the name of the tasks, not the name of the statistical procedure.
* `CogStat` menu includes the items related to the software in general, such as `Help`, `Preferences` (unlike in other software, not in the `Edit` menu, which doesn't make too much sense), `Exit` (unlike in other software, not in the `File` menu, which solution would also be weird), etc.
* Most menus should include a shortcut.

### Dialogs

* They should be as simple as possible. Smart details should be included in the decision tree behind those dialogs.
* OK button should be disabled until necessary details are set. [#114](https://github.com/cogstat/cogstat/issues/114)
* Variable selection
  * When relevant, source variable list should be on the left side, and selected variables for the analysis should be on the right side.
  * Variables chosen for an analysis should be removed from the source list.
  * When a variable is not chosen anymore, it should be sent back to the source list to its original position
  * Singular/plural labels should reflect if a single or multiple variables are allowed: e.g., "variable" for single, "variables" for multiple, and "variable(s)" for either single or multiple variables. TBD Should we hint if a setting is optional?
  * TBD When the target list includes some information the source should be matched with (as in variable comparison with multiple factors), where do the chosen source items land? What happens with the chosen variables when the factor number and/or factor level numbers change?
* Dialogs should be resizable, tab order should be set, shortcut keys should be assigned to buttons (and maybe everything except the variable lists).
 
See also the [GUI related issues](https://github.com/cogstat/cogstat/issues?q=is%3Aissue+is%3Aopen+label%3AGUI).