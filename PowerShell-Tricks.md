If you've looked at how the scripts work, you may have wondered why they go to all the trouble to parse the todo.txt file into a set of objects instead of just using Select-String/Set-Content (the PowerShell equivalent of sed/awk) to do text manipulation. 
It's certainly possible to do everything we need using text manipulation in PowerShell, and it can be done in about the same amount of code that we'd use for the sh equivalent. But PowerShell has an affinity for .NET objects; that's where it really stands out as a CLI.
In addition to the 'todo' function (familiar to todo.sh users), the todo.txt-PowerShell module exports functions for dealing directly with the Task and TaskList objects which are created when the todo.txt file is parsed. If you try this command:

    Get-Todo

You'll see the results come back as table-formatted .NET objects. Using the '|' (pipe), you can pipe the objects into other PowerShell commands. For example, you can filter out all of your tasks which don't have any contexts:

    (Get-Todo) | where {$_.Contexts.Count -eq 0}

'Get-Todo' normally returns a TaskList object; the parentheses around 'Get-Todo' in the command above coerce it into an array of Task objects which then get piped into the 'where' command. The results are all the Tasks which don't have a context. You can do the same thing with Projects:

    (Get-Todo) | where {$_.Projects.Count -eq 0} 

You can bascially pipe the Tasks into any PowerShell cmdlet; for example, to sort them alphabetically by the body of the task, you can

    (Get-Todo) | sort -property Body

Or you can get all of the tasks with item numbers between 40 and 52:

    (Get-Todo) | where {($_.ItemNumber -lt 52) -and ($_.ItemNumber -gt 40)}

You can also pipe 'Get-Todo' into a WPF-based grid view:

    (Get-Todo) | Out-GridView

