# Deployment Instructions  
These instructions supplement the primary README.md  
What is not covered in these instructions:  
* Server setup
* Virtual environment setup

## ooi-ui  

It is recommended to perform a clean installation of the application.  

Ensure changes in config.yml are migrated to config_local.yml if re-use of existing config_local.yml.  

1. Get the code  

    `git clone https://github.com/asascience-open/ooi-ui.git`

2. Edit the config.yml or config_local.yml to match your environment  

3. Install python packages

    `pip install -r requirements.txt`

4. Load JS libraries  

    `npm install`  
    `bower install`  
    `grunt`  

3. Start the app

## ooi-ui-services