# CSS

Tipi supports CSS if an extra library is used.

## Applying CSS
If the CSS library is in use, then all tipi components will automatically try to apply CSS on instantiation, if the definition states `applyCSS="true"`.
This is before the onInstantiate event is fired. Say the locale is "nl" and the sublocale is "knvb" then at instantiation of the "personWindow", the following files will be applied in this order (so the last definition wins out):
* main.css
* main_nl.css
* main_nl_knvb.css
* personWindow.css
* personWindow_nl.css
* personWindow_nl_knvb.css

## CSS caching
When a component definition is cached, at the same time the CSS definitions for the component will be cached, if the definition states `applyCSS="true"`. The following locations will be checked in this order and the first location with any of the three expected files will be used for the personWindow (found at tipi/relation/personWindow.xml):
* tipi/relation/
* resource/css/relation/
* resource/css/

## Re-applying CSS
If it is necessary to reapply CSS at any time other than instantiation, the following action can be used:
```
<applyCss component="{component:/~}" skipMainCss="true" forceReloadCssDefinition="true"/>
```
The two boolean attributes are optional and default to false. 
`skipMainCss` tells the system to skip the three main*.css files when applying, effectively only applying the component specific CSS.
`forceReloadCssDefinition` tells the system to first reload the definitions for this component into the cache.

Using this action on a definition where `applyCss="false"` (or unspecified) means that only the main CSS will be applied.

## CSS at showInfo/showWarning/showError/showQuestion
It is now also possible to use CSS for these custom dialogs. The CSS definitions can be found in the file `messages*.css` (same mechanism for locale and sublocale) and are shared globally. The cssClass matched is the value of the text attribute of the action used.
Eg.
```
<showInfo text="'messageCannotDeleteVessel'"/>
```
does a showInfo checking the cssClass `messageCannotDeleteVessel`. If not found, the text displayed is simply "messageCannotDeleteVessel".
