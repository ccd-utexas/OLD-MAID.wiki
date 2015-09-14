The Process Log displays a thorough history of all calculations and data manipulations made.  It will be autosaved so that no one will ever have to wonder how a given data product was generated, leading to fully reproducible science (what?!).

The Process Log dock item is **d2**.

Messages can be sent to the log using the log(text,level) command:

    def log(text,level=0):
        '''log messages to the process log and log file
        
        text is the message for the log
        level indicated how important it is:
        level=0: Routine background process: gray text;
        level=1: User influenced action: black text;
        level=2: Major change: bold black;
        level=3: Warning message: bold red; 
        '''
        colors = ['darkgray','black','black','red']
        prefix = ['','','','WARNING: ']
        fontweight = [50,50,75,75]
        if level in range(4):
            processLog.setTextColor(QtGui.QColor(colors[level]))
            processLog.setFontWeight(fontweight[level])
            processLog.append(prefix[level]+text)
        else: log('Level assigned to message "'+text+'" out of range.',level=3)
