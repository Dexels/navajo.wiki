# Examples for global methods, local methods and local variables

## Local and global methods
Local and global methods are defined as children of any component element and consist of any list of actions (similar to block).
Global methods are saved globally and need to have a unique name (otherwise an exception is thrown). Note that the component defining the global method needs to have been instantiated to have access to the global method.

Local methods are saved at the first component implementing `ScopeLimit` up the component tree. Currently, `ScopeLimit` is implemented by windows, dialogs, frames & screens. In order words, the following two definitions of localmethods are equivalent, both are saved at the personInsertWindow:
     <d.window name="personInsertWindow">
     	<localmethod name="TestLocalPersonWindowMethod">
 			<debug value="'Executing TestLocalPersonWindowMethod'"/>
     	</localmethod>
         <l.verticalbox>
             <!-- Hidden message labels -->
             <c.label id="messageOptionInsertKernelMember" />
         </l.verticalbox>
     </d.window>

     <d.window name="personInsertWindow">
         <l.verticalbox>
             <!-- Hidden message labels -->
             <c.label id="messageOptionInsertKernelMember" >
 		    	<localmethod name="TestLocalPersonWindowMethod">
 				<debug value="'Executing TestLocalPersonWindowMethod'"/>
     			</localmethod>
             </c.label>
         </l.verticalbox>
     </d.window>

Because local methods are saved at a component, they are lost when the component is disposed.

Names of local methods are supposed to be unique per ScopeLimited component. However, no exception is thrown, the definition is just overwritten.

## Executing global and local methods
Calling methods is done with the executeMethod action, like this:
     <d.window name="personInsertWindow">
     	<localmethod name="TestLocalPersonWindowMethod">
 			<debug value="'Executing TestLocalPersonWindowMethod'"/>
     	</localmethod>
         <onInstantiate>
             <executeMethod name="'TestLocalPersonWindowMethod'"/>
             <executeMethod name="'TestLocalPersonWindowMethod'" rootComponent="{component://init/desktop/personWindow}"/>
         </onInstantiate>
     </d.window>

The first call with find the method and execute it. The second call will actually not find the method. This is because of the extra parameter rootComponent passed along.
RootComponent does two things:
* Changes the rootComponent used when trying to find the localmethod.
* Any references and variables and paths in the method are resolved with respect to the rootComponent.
If rootComponent is not specified, the component of the executing event is taken as basis.

You use the same method to execute global methods. Note however that without a specific rootComponent, the base component is actually `{component://}`, ie the parent of init.

When trying to find the local or global method to execute, if a local method is found with the gaven name, it takes precedence.

If failing to find a local or global method, it will log a warning and do nothing.


## Local variables

We already have a mechanism in place to save global variables. The disadvantage here is that this list is never cleaned up and there is a risk of using a name that is already in use.

Hence the implementation of local variables.

When defined, local variables are saved at the same component that a local method would've been saved at, ie a ScopeLimited component (window, dialog, frame, screen).

Local variables are also lost if the component containing the variable is disposed.

Say we have the following definitions at personWindow & personInsertWindow:
     <d.window name="personWindow">
     	<localmethod name="TestLPM">
 			<debug value="'Executing TestLocalPersonInsertWindowMethodWithParam ' + {local:/MarteTest}"/>
     	</localmethod>
         <onInstantiate>
 			<setValue to="{localref:/MarteTest}" from="'MarteTestPersonWindow'"/>
         </onInstantiate>
     </d.window>


     <d.window name="personInsertWindow">
     	<localmethod name="TestLM">
			<debug value="'Executing TestLocalPersonWindowMethod'"/>
 			<setValue to="{localref:/MarteTest}" from="'MarteTestPersonInsertWindowLocal'"/>
     	</localmethod>
     	<localmethod name="TestLPM">
 			<debug value="'Executing TestLocalPersonWindowMethodWithParam ' + {local:/MarteTest}"/>
     	</localmethod>
         <onInstantiate>
             <executeMethod name="'TestLPM'"/>
             <executeMethod name="'TestLPM'" rootComponent="{component://init/desktop/personWindow}"/>
             <executeMethod name="'TestLM'"/>
             <executeMethod name="'TestLPM'"/>
             <executeMethod name="'TestLPM'" rootComponent="{component://init/desktop/personWindow}"/>
         </onInstantiate>
     </d.window>

This will give different output depending on the status of personInsertWindow & personWindow.

Case 1: personWindow is not instantiated, and personInsertWindow is being instantiated (the --- I added myself):
     TipiExecuteMethod - Exec method TestLPM, rootComponent personInsertWindow/tipi://init/desktop/personInsertWindow
     TipiDebugOutput - ******** DEBUG *********
     TipiDebugOutput - VALUE: >Executing TestLocalPersonWindowMethodWithParam <
     TipiDebugOutput - TYPE: >string<
     TipiDebugOutput - ******** END *********
     -----------------------------------------------------------------------------------------------------
     TipiExecuteMethod - TipiExecuteMethod: Cannot find local nor global method with name TestLPM 
     -----------------------------------------------------------------------------------------------------
     TipiExecuteMethod - Exec method TestLM, rootComponent personInsertWindow/tipi://init/desktop/personInsertWindow
     TipiDebugOutput - ******** DEBUG *********
     TipiDebugOutput - VALUE: >Executing TestLocalPersonWindowMethod<
     TipiDebugOutput - TYPE: >string<
     TipiDebugOutput - ******** END *********
     -----------------------------------------------------------------------------------------------------
     TipiExecuteMethod - Exec method TestLPM, rootComponent personInsertWindow/tipi://init/desktop/personInsertWindow
     TipiDebugOutput - ******** DEBUG *********
     TipiDebugOutput - VALUE: >Executing TestLocalPersonWindowMethodWithParam MarteTestPersonInsertWindowLocal<
     TipiDebugOutput - TYPE: >string<
     TipiDebugOutput - ******** END *********
     -----------------------------------------------------------------------------------------------------
     TipiExecuteMethod - TipiExecuteMethod: Cannot find local nor global method with name  TestLPM

As you can see, the second and fifth method calls who are looking in personWindow (rootComponent) haven't found the method. The third method call sets a local variable and the fourth call succesfully finds this value.

Case 2: personWindow has been instantiated, and personInsertWindow is being instantiated
     TipiExecuteMethod - Exec method TestLPM, rootComponent personInsertWindow/tipi://init/desktop/personInsertWindow
     TipiDebugOutput - ******** DEBUG *********
     TipiDebugOutput - VALUE: >Executing TestLocalPersonWindowMethodWithParam <
     TipiDebugOutput - TYPE: >string<
     TipiDebugOutput - ******** END *********
     -----------------------------------------------------------------------------------------------------
     TipiExecuteMethod - Exec method TestLPM, rootComponent personWindow/tipi://init/desktop/personWindow
     TipiDebugOutput - ******** DEBUG *********
     TipiDebugOutput - VALUE: >Executing TestLocalPersonInsertWindowMethodWithParam MarteTestPersonWindow<
     TipiDebugOutput - TYPE: >string<
     TipiDebugOutput - ******** END *********
     -----------------------------------------------------------------------------------------------------
     TipiExecuteMethod - Exec method TestLM, rootComponent personInsertWindow/tipi://init/desktop/personInsertWindow
     TipiDebugOutput - ******** DEBUG *********
     TipiDebugOutput - VALUE: >Executing TestLocalPersonWindowMethod<
     TipiDebugOutput - TYPE: >string<
     TipiDebugOutput - ******** END *********
     -----------------------------------------------------------------------------------------------------
     TipiExecuteMethod - Exec method TestLPM, rootComponent personInsertWindow/tipi://init/desktop/personInsertWindow
     TipiDebugOutput - ******** DEBUG *********
     TipiDebugOutput - VALUE: >Executing TestLocalPersonWindowMethodWithParam MarteTestPersonInsertWindowLocal<
     TipiDebugOutput - TYPE: >string<
     TipiDebugOutput - ******** END *********
     -----------------------------------------------------------------------------------------------------
     TipiExecuteMethod - Exec method TestLPM, rootComponent personWindow/tipi://init/desktop/personWindow
     TipiDebugOutput - ******** DEBUG *********
     TipiDebugOutput - VALUE: >Executing TestLocalPersonInsertWindowMethodWithParam MarteTestPersonWindow<
     TipiDebugOutput - TYPE: >string<
     TipiDebugOutput - ******** END *********

As you can see, the second and fifth method calls have now succesfully found the localMethod definition from the personWindow, and are also finding the local variable which was set at the instantiation of the personWindow.
The first, third and fourth method calls still behave the same as if the personWindow wouldn't have been there.