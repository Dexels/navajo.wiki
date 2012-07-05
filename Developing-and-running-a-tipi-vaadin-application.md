## Setting up

(This is kinda tailored to the memberportal app. Other Tipi/Vaadin apps should be very similar)

 - Make sure navajo has been cloned and is building properly
 - I'll assume for now that you'll have the memberportal application checked out. (it's easiest if you clone it here: ~/git/memberportal)
 - Go to Run (or Debug) -> Run configurations
 - There should be a configuration called: 'Memberportal Tipi Vaadin'
 - Switch to the arguments tab. You'll probably need to edit the VM parameters, specifically:

    -Dtipi.vaadin.context=/Users/frank/git/memberportal/com.sportlink.memberportal.tipi|test|knvb

Change that to the actual file path where your member portal app has been cloned (note: ~ symbols don't seem to work)

 - Click 'Run'
 - Take a browser to: [http://localhost:9090/](http://localhost:9090/) this should start your app.
 - You can also use: [http://localhost:9090/?debug&restartApplication](http://localhost:9090/?debug&restartApplication) This will add a small Vaadin debug window (can be useful for debugging some layout issues, and it will *restart the vaadin app every time you do a page reload.* This can be useful because new tipi edits will be picked up then.
