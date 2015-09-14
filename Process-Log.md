The Process Log displays a thorough history of all calculations and data manipulations made.  It will be autosaved so that no one will ever have to wonder how a given data product was generated, leading to fully reproducible science (what?!).

The Process Log dock item is **d2**.

Messages can be sent to the log using three custom function calls.  Each call writes both to the displayed log in the GUI, and to a file in the data folder.  The three tiers of messages are:

 * Categorical: Indicates that a new *type* of process is beginning, such as Star Selection, Online Reduction, Final Writeout, etc.  Text is bold and black in GUI display.

 * Basic: This is the really boring stuff.  Star was selected, new data read in, etc. Text is black in display.

 * Warning: Something went wrong.  ProEMOnline will keep track of all issued warnings and flag the final data products as suspicious.  Test is bold and red, with WARNING in all caps.