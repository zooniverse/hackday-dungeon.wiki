Your bot must be read data from STDIN, and output exactly two actions on STDOUT.

# Input

The game engine will call your script and send in the current game state on STDIN. The data is formatted as JSON.

# Output

On STDOUT, write which actions you want your bot to take. See [Actions][] for a list of valid actions. You must output exactly two actions. Actions are whitespace separated, and will be evaluated in order. 

# Example

```ruby
require 'json'
state = JSON.parse(STDIN.read)
puts "move_left melee_left"
```

is a fully functional bot script.