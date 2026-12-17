# scripts
Where I put my shell scripting projects.

### autoignore
autoignore is designed to take inputs from a gitignore template and output only those items which appear in your repository.
Takes input and output files as args:
```
./autoignore gitTemplate .gitignore
```

### run
run is an execution shortcut for Monkeys Typing. Takes main function and parameters as argument:
```
./run Mario 20 20 2 20 2 true
```

Default values:
```
Main file   = Playground
population  = 50
initActions = 100
addRate     = 1
addNum      = initActions
numParents  = 2
algToggle   = true
```

### ddos
ddos is a very basic denial-of-service script that establishes recurring background processes to tie up your computer's processor. It works by defining a function named ":" that calls itself twice, once in the foreground and once in the background, and then immediately calling the function. This creates a rapidly branching tree of processes that consumes CPU time and process table slots until the system can no longer function.   
If you happen to be stupid enough to run this script, restarting your computer will stop the attack.

### ghci-doom
Uses ghci to reverse the 0.. range, leading your computer to attempt to compute infinity. Make sure to kill the shell after ending the program, as the cached RAM will still be locked down, making the effects last until the CLI is restarted.

### Coremax
Runs a background script designed to max out a CPU core, in parallel, for the number of cores in your computer. In other words, this program maxes out every core in your computer, and requires process monitor usage to kill all of the processes.

### GetErrNo
Counts build warnings in a .NET project. Takes proj file as an argument.

### prog-bar
Demonstrates two forms of shell progress bar:  
`progress_bar`: A general-purpose progress bar  
`smooth_bar`: A progress bar that uses ASCII unicode blocks to make a smooth bar

### FK2M
Uses the Fibonacci sequence to convert between miles and kilometers  
Usage:  
`./fk2m 5702887 miles` outputs:  
Direct calculation: 9177907.0 kilometers  
Fibonacci conversion: 9227465 kilometers  
`./fk2m 5 km` outputs:  
Direct calculation: 3.1 miles  
Fibonacci conversion: 3 miles  

### TTS
Uses AppleScript to provide CLI TTS support  
Text supplied will be said in Siri's default voice:  
`tts "Hello, world!"`  
You can also supply a specific voice to speak in:  
`tts "Hello, world!" "Organ"`  
Note that outputs from shell commands can also be read:  
`tts "$(cat ~/.bashrc)"`

### QlHpA
Q-learning Hyperparameter Adjustment  
Run with one of:  
```
  EPOCHS=<epochs> ALPHA=<alpha> GAMMA=<gamma> EPSILON=<epsilon> vim -es -c "source setEpochs.vim" -c "wq" <target file>
```  
```
  sed -f QlHpA.sed | sed -E -i '' -f - <target file>
``` 
Sed is much faster, but vim allows parameterization.

### sizeof  
Combines the output of `ls -lh` and `du -sh *` for detailed size data

### gen-pw
A Lua script that takes in a key string (defaulting to an XKCD reference) and jumbles it up for password strength

### dist
Takes in a GitHub username and outputs the aggregated Linguist distribution across all of their repos
