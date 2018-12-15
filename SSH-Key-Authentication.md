Generate a Private Key:

    Windows does not come with a native tool or program for creating private keys, so download PuttyGen from here:
        https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
    Launch PuttyGen and click Generate to generate a new public/private key pair (default is 2048 bit SSH-2 RSA key)
        Move the mouse over the blank area until enough randomness is generated
        Set a Key passphrase and click Save private key
            Save the key somewhere secure that you will be able to recall
        Copy out the Public key as this will be used in a moment
    Close PuttyGen

 

Configure Putty to use your Private Key:

    Windows does not come with a native tool or program for SSH, so download Putty from here:
        https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
    Launch Putty
        Expand Connection > SSH > highlight Auth
            Click Browse under "Private key file for authentication" and select your previously generated private key
        Click Session, specify the Host Name and Port of the server to log into, type in a friendly name under "Saved Sessions" and click Save for future use
        Click Open to launch an SSH session utilizing your Private Key for authentication

 

Configure Server to use your Public Key:

    In order for a server to utilize your Private/Public key for authentication, you must have your Public Key saved to your user's Home folder within ~/.ssh/authorized_keys
        This is assuming your user has already been created, which can be accomplished on Unix or Linux via "adduser %username%", replacing %username% with the actual intended user
    SSH into the server using password authentication of the user you're configuring and run the following commands to configure your home folder with your Public Key, as well as the proper permissions (without setting these permissions as below key authentication will fail which can be seen in the /var/log/secure log file indicated by "Authentication refused: bad ownership or modes for file"
        mkdir .ssh
        chmod 700 .ssh
        cd .ssh
        cat > authorized_keys
            #Paste in your Public Key from earlier, press Enter, then press CTRL+D
        chmod 600 authorized_keys
        exit
    Profit!