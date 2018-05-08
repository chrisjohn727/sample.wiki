The data context selector UI component is implemented as an angular directive, giving a new html tag to use in templates where data context should be possible to select.

It has these attributes:

* type - This will filter the data context items bound to the selection component. If no parent is specified it will be populated with root elements of this type. If parent context is specified it will display data context elements of given type that exists of children of the active data context item set for the parent context.
* depth - How many levels of the hierarchy should the control initially show.
* labels - Labels for the different hierarchy levels. Comma separated. Will be run through translator.
* maxDepth - The max number of hierarchical levels should be possible to drill down. An active item for a selector context is set when a) no more children exists, b) selection depth equals current depth
* parent - The parent context (if any). If the active item in the parent context changes the selection of a child selector will be invalidated.
* id - Identifier for this selector. It will be the context used when the active item for the selector is set against the data context service. It's also the reference to use in the "parent" property of related selectors.

```
<selector-data-context class="selector-data-context" type="Folder" ng-attr-id="<a href="/mediawiki/index.php?title=Template:Vm.activeCurve.guid&action=edit&redlink=1" class="new" title="Template:Vm.activeCurve.guid (page does not exist)">Template:Vm.activeCurve.guid</a>" parent="WellboreSelector" depth="2" max-depth="2" labels="KOGT.SelectLog,KOGT.SelectCurve">
</selector-data-context>
```
The selector example above will generate this UI:

