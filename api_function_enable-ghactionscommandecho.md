## `Enable-GHActionsCommandEcho`

SYNOPSIS
    GitHub Actions - Enable Command Echo


SYNTAX
    Enable-GHActionsCommandEcho [<CommonParameters>]


DESCRIPTION
    Enable echoing of workflow commands, the workflow run's log will show the command itself; The `add-mask`, `debug`, `warning`, and `error` commands do not support 
     echoing because their outputs are already echoed to the log; Secret `ACTIONS_STEP_DEBUG` will ignore this.


RELATED LINKS

REMARKS
    To see the examples, type: "Get-Help Enable-GHActionsCommandEcho -Examples"
    For more information, type: "Get-Help Enable-GHActionsCommandEcho -Detailed"
    For technical information, type: "Get-Help Enable-GHActionsCommandEcho -Full"

