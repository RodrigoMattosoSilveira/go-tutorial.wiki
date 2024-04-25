* I, as a software engineer, want to navigate to and write software on a workspace: `~/projects/workspace`
  * Open /Users/rodrigosilveira/rmsrc/zsh/.zshenv
    * Comment out, if not already commented out 
      * `#export GOPATH=$HOME/go`
      * `#export GOBIN=$HOME/go/bin`
    * Either Copy, Paste, and Edit, or Edit an existing entry
      * `export GOPATH=$HOME/projects/workspace`
      * `export GOBIN=$GOPATH/bin`
    * Restart the ZSH shell
    * Navigate to new workspace