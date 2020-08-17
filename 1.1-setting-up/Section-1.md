 Section 1: setting up!
===========

This section explains how to get set up your machine to follow along


Setting up (MacOS)
-----------
The first thing you will need to do is setting up your Mac for development. With the following steps you end up with a 
nice and clean development environment that you can further customize to your hearts desire.

 - [ ] [`Command Line Tools for Xcode`](https://download.developer.apple.com/Developer_Tools/Command_Line_Tools_for_Xcode_11.5/Command_Line_Tools_for_Xcode_11.5.dmg)  
    Apple developed Xcode as a developer environment for MacOs. Several of the developer tools we are going to be 
    setting up depend on Xcode. Hence, we will install the `Command Line Tools for Xcode`. It include compilers and 
    other tools that will allow you to build things from source,
    
    * Installing `Command Line Tools for Xcode`:
        * It is available through the _App Store > Updates_
        * Alternatively, it can be installed manually by running the following in a `terminal` window:
          ```bash
          sudo xcode-select --install
          ```
    * Once the installation has completed, we can check that everything works OK by running the following command in a 
      terminal window:
      ```bash
      git --version
      ```
      With this, we are checking that Version Control - i.e. `git` - is installed correctly. With xcode installed, we
      can proceed with the next steps of settings up our MacOS. 
 
 - [ ] [`Homebrew`](https://brew.sh/)  
    Homebrew calls itself The missing package manager for macOS and is an essential tool for 
    any developer. Once Homebrew is installed, it can be used through the `brew`-command in your terminal.
    
    * To install, run the following in a `terminal` window:
      ```bash
      sh -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
      ```
      To be able to use `brew` you need to start a new `terminal` session.
     
    * After that you should make sure everything is working by running:
      ```bash
      brew doctor
      ```
      If everything is good, you should see no warnings, and a message that you are `"ready to brew!"`.

 - [ ] [`iTerm2`](https://www.iterm2.com/)
    iTerm2 is a replacement for `MacOs Terminal` and the successor to `iTerm`. `iTerm2` brings the terminal into the 
    modern age with [features](https://www.iterm2.com/features.html) you never knew you always wanted; most notably 
    Split Panes and Autocomplete - but there is so much more! It is free software and you can find the source code on 
    [`Github`](https://github.com/gnachman/iTerm2).
    
    * To install, run the following in a `terminal` window:  
      _(note that we are using `brew` (Homebrew) for this installation)_
      ```bash
      brew cask install iterm2
      ```
    * You can now close your `terminal` and never look back :)

 - [ ] [`zsh`](http://zsh.sourceforge.net/FAQ/zshfaq01.html#l3)
    The `Z` shell - also known as `zsh` - is a Unix shell that is built on top of `bash` (the default shell for `macOS`)
    with additional features. It is recommended to use `zsh` over the default `bash` as it is all in all a lot more 
    capable; and once you get used to the more extensive features it provides, there's simply no going back...
    
    * To install, run the following command:  
      ```bash
      brew install zsh
      ``` 
    
 - [ ] [`Oh My Zsh`](https://github.com/robbyrussell/oh-my-zsh)  
    `Oh My Zsh` is an open source, community-driven framework for managing your `zsh` configuration. It comes with a 
    bunch of features out of the box, significantly improving your terminal experience.
    
    * To install, run the following command:  
      ```bash
      sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
      ```
    
    * The installation script should set `zsh` as your default shell. In case it doesn't you can do it manually by 
    running the following:  
      ```bash
      chsh -s $(which zsh)
      ```
 
 - [ ] Configuring and customizing `zsh`  
    The out-of-the-box configuration of `Oh My Zsh` is very usable but you probably (at some point) want to customize 
    it to suit your needs. The [Official Wiki](https://github.com/robbyrussell/oh-my-zsh/wiki) contains a lot of 
    useful information if you want to deep dive into what you can do with `Oh My Zsh`. I'll cover the basics here.
     
    * `Oh My Zsh` and `zsh` store their configuration in a file named `.zshrc` in your `$HOME` directory. You can 
      typically access it by running this command 
      ```bash
      ~/.zshrc
      ```
    
    * __Plugins__:  
      `Oh My Zsh plugins` allow you to add functionality of many sorts to your shell just by enabling them. They are 
      each documented in the README file in their respective `plugins/` folder.

      Enable a plugin by adding its name to the plugins array in your `.zshrc` file (found in the $HOME directory)
      > Note: You'll find a full list of all available plugins on the 
      > [Oh My Zsh Official Wiki](https://github.com/ohmyzsh/ohmyzsh/wiki/Plugins).
      
      _Some useful plugins_: 
      
        * [brew](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/brew): adds several aliases for common brew 
          commands.
        * [osx](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/osx): provides a few utilities to make life 
          more enjoyable on macOS
        * [git](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git): git plugin provides many aliases and a 
          few useful functions
        * [pip](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/pip): adds completion for pip, the Python 
          package manager
        * [python](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/python): adds several aliases for useful 
          python commands
        * [colored-man-pages](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/colored-man-pages): adds colors to 
          man pages
        * [colorize](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/colorize): syntax-highlight file contents 
          of over 300 supported languages and other text formats
        * [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting): provides syntax highlighting 
          for zsh, enabling highlighting of commands whilst they are typed
            * run the following command to install `zsh-syntax-highlighting`
              ```bash
              git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
              ```
        * [zsh-autosuggestions](): suggests commands as you type based on history and completions
            * run the following command to install `zsh-syntax-highlighting`
              ```bash
              git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
              ```
      
        Enable any plugin you want by adding its name to the plugins array in the `plugins` section in your 
        `~/.zshrc` file. If you would want to enable all the useful plugins mentioned above, it would look like this:
        ```bash
        plugins=(
            brew 
            osx
            git 
            pip 
            python 
            colored-man-pages 
            colorize 
            zsh-syntax-highlighting 
            zsh-autosuggestions
        )
        ```
    
    * __Themes__:  
      `Oh My Zsh` has [over one hundred and fifty themes](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes) bundled that 
      can be used for customizing the look and feel of your shell. Most of the themes have 
      [screenshots on the wiki](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes). Check them out!

      _Selecting a Theme_:
      Robby's theme is the default one. It's not the fanciest one; not the simplest one; just the right one (for him).  
      Once you find a theme that you'd like to use, you will need to edit the `~/.zshrc`-file. You'll see an 
      environment variable (all caps) in there that looks like:
      ```bash
      ZSH_THEME="robbyrussell"
      ```
      To use a different theme, simply change the value to match the name of your desired theme. For example:
      ```bash
      ZSH_THEME="agnoster" # (this is one of the fancy ones)
      # see https://github.com/ohmyzsh/ohmyzsh/wiki/Themes#agnoster
      ```
    
    * Once you have customized / changed your `~/.zshrc`-file, you need to restart your shell;
        * you can do this by simply closing and reopening your terminal window
        * alternatively you can run the following command to force your shell to 'reload':
          ```bash
          source ~/.zshrc
          ```

 - [ ] [`Python`](https://www.python.org)  
    Now we get to finally install [`python 3.8.5`](https://www.python.org/downloads/release/python-385/) using 
    Homebrew.
    
    * Run the following command:
      ```bash
      brew install python3
      ```
    
    * Confirm python is installed correctly by running the following command:
      ```bash
      python3 --version
      ```
      You should get a response that looks like this: `Python 3.8.5`

- [ ] Python package manager - i.e. `pip`
    some text...  
       
    To install:  
    
    * First we download the required file with this command
      ```bash
      curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
      ```
      
    * Then, we simply tell python to run this file, which will have it install `pip`
      ```bash
      python3 get-pip.py
      ```

- [ ] kite
  Kite is an AI assistant giving developers 'superpowers'.
  * Go to https://www.kite.com/download/ and follow on-screen instructions

 
### Choosing an IDE
Choosing the right IDE is very important for an aspiring Python developer.

My personal preference goes to PyCharm:
* JetBrains Pycharm
  JetBrains is most well-known for creating IntelliJ (IDEA), which focuses mostly on JVM development (Java, Kotlin, 
  Scala, etc.). They also offer an IDE for Python Developers; they call it __THE__ IDE for [Python] Developers. 
  
  My personal favorite feature of PyCharm is how well it integrates your Development Environment, Terminal, Version 
  Control (i.e. GIT), as well as the built-in management for Python virtual environments.
  
  Pycharm is available in 3 different versions:
  * [Professional (Free trial)](https://www.jetbrains.com/pycharm/download/#section=mac)   
      Comes with the most extensive features. Meant for both Scientific and Web Python development. With support for 
      HTML, JS, and SQL.
  * [Community Edition (Free, open-source) - a.k.a. CE](https://www.jetbrains.com/pycharm/download/#section=mac)  
      For pure Python development. Although very feature rich, some of the more exclusive features from the 
      Professional version are missing. The Community Edition is recommended for the beginner levels; when first 
      learning Python, you will not 
  * [Educational (Free, open-source) - a.k.a. Edu](https://www.jetbrains.com/pycharm-edu/)  
      A Professional Tool to Learn and Teach Programming with Python

There are several options for IDEs.
 * Sublime Text
 * Microsoft Visual Studio Code
 * Microsoft Visual Studio
 * Atom
 * JetBrains IntelliJ IDEA
 * Notepad++ (Windows OS only)
 * VIM
 * Eclipse
 * Xcode
 * iPython / Jupyter
