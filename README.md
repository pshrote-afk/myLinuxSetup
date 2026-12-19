# myLinuxSetup
laying brick after brick

### Commands
1. How to see live logs in a different terminal

`> func start | tee /tmp/upload.log`

Another terminal:
`> tail -f /tmp/upload.log`

`tail` reads and prints the last 10 lines at the end of a file, and -f keeps the command running to display new lines live as they are added.
