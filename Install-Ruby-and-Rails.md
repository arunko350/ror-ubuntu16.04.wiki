# Ruby Installation

### Pre-check ruby installation
Make sure that you don't already have any version on ruby installed in your system. You can do that by checking the ruby version. Type this command in the terminal window - `ruby -v` .

If your output is an error message, then there is no ruby installed -  
`The program 'ruby' is currently not installed. You can install it by typing:  
sudo apt install ruby
`

If your output is a valid version number, then you already have ruby installed. **You can skip this installation step** -  
`
ruby 2.3.1p112 (2016-04-26) [x86_64-linux-gnu]
`

### Ruby installation steps

If you got an error message in the above section, then you need to install ruby into your system. To do that -
1. Open a terminal window
2. Enter the command - `sudo apt install ruby`
3. Press _'Y'_ when you are prompted for Yes or No
4. This should now install the latest stable release of ruby into your system
   > **Note:** If you get any error, then please browse around the internet if someone already have the same error and had got a solution for it. If not, then raise an issue [HERE](https://github.com/arunko350/ror-ubuntu16.04/issues/new) mentioning the complete error message.
5. After the installation is complete, you can re-check your ruby version to confirm the installation - `ruby -v`


***

# Rails Installation

### Pre-check rails installation
If you have installed the ruby newly, then you need to install rails anyway. But, if you already had ruby installed, then verify if you also have rails installed already - `rails -v`

This should return below error message if not already installed -  
`
The program 'rails' is currently not installed. You can install it by typing:  
sudo apt install ruby-railties
`

If your output is a valid version number, then you already have ruby installed. **You can skip this installation step** -  
`
Rails 4.2.6
`

### Rails installation steps
1. Open a terminal window
2. Enter the command - `sudo apt install ruby-railties bundler`
3. Press _'Y'_ when you are prompted for Yes or No
4. This should now install the latest stable release of rails into your system
   > **Note:** If you get any error, then please browse around the internet if someone already have the same error and had got a solution for it. If not, then raise an issue [HERE](https://github.com/arunko350/ror-ubuntu16.04/issues/new) mentioning the complete error message.
5. After the installation is complete, you can re-check your rails version to confirm the installation - `rails -v`