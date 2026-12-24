---
Summary: The session is still being written by Sam.
Part:
type: session
sessionNum: <% tp.user.getNewSessionNumber(tp) %>
dg-publish: false
icon: session
attendance:
  - "[[Sam Gallon]]"
  - "[[Rowan Hales]]"
  - "[[Tom Brothers]]"
  - "[[Caleb Hamlet]]"
  - "[[Jae Knight]]"
writer:
---
# Session Information
**Session Date:** <% tp.file.creation_date("Do MMM Y") %> 
**Saga**: `=this.Part`
**Attendance:** `=this.attendance`
**Note Writer:** `=this.writer`
<% tp.file.rename("Session " + tp.user.getNewSessionNumber(tp)) %>
# Session Summary 
#INFORMATION_MISSING_OR_OUT-OF-DATE 

# Full Session Notes
`=this.Summary`



# Trivia & Notes
- 

# Footnotes

