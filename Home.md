Welcome to the solution-snapshotter wiki!

To Run Via Command Line:

open command line console to C:\
then go to the folder where the exe and config file is:

>solution-snapshotter.exe from-file input.config

You can also run the same command manually:

> solution-snapshotter.exe inline --template-name "Meridian.Microservice" --template-description "This is a template project for Microservices with folder and code organization structure." --path-to-sln "C:\Projects\Rubicon\Meridian.Users\Meridian.Users.sln" --root-project-namespace "Meridian.Users" --folders-to-ignore "bin" "packages" "obj" "lib" ".git" ".vs" "node_modules" "TestResults" --file-extensions-to-ignore ".csproj.user" --vsix-display-name "Meridian Microservice Template Extension" --vsix-description "This is a template extension for Microservices with folder and code organization structure." --vsix-more-info "http://tfs02:8080/tfs/MeridianBaseProduct/Rubicon.Playground/_git/Meridian.Users" --vsix-getting-started "http://tfs02:8080/tfs/MeridianBaseProduct/Rubicon.Playground/_git/Meridian.Users" --vsix-price-category free --vsix-qna-enable true --vsix-categories "other templates" --vsix-internal-name "Meridian.Microservice.Template" --vsix-overview-md-path "readme.txt" --template-wizard-assembly "Wizard" --vsix-version 1.0 --vsix-publisher-full-name "Heena Patel" --vsix-publisher-username "hpatel"  



Run below to create an extension for the classic solution
> solution-snapshotter.exe inline --template-name "Meridian.Microservice.Classic" --template-description "This is a template project for Microservices with classic three tier design folder and code organization structure." --path-to-sln "C:\Projects\Rubicon\Meridian.Users.Classic\Meridian.Users.Classic.sln" --root-project-namespace "Meridian.Users" --folders-to-ignore "bin" "packages" "obj" "lib" ".git" ".vs" "node_modules" "TestResults" --file-extensions-to-ignore ".user" --vsix-display-name "Meridian Microservice Classic Template Extension" --vsix-description "This is a template extension for Microservices with classic three tier desing for folder and code organization structure." --vsix-more-info "http://tfs02:8080/tfs/meridianbaseproduct/Rubicon.Playground/_git/Meridian.Users.Classic" --vsix-getting-started "http://tfs02:8080/tfs/meridianbaseproduct/Rubicon.Playground/_git/Meridian.Users.Classic" --vsix-price-category free --vsix-qna-enable true --vsix-categories "other templates" --vsix-internal-name "Meridian.Microservice.Classic.Template" --vsix-overview-md-path "readme.txt" --template-wizard-assembly "ClassicWizard" --vsix-version 1.0 --vsix-publisher-full-name "Heena Patel" --vsix-publisher-username "hpatel"  



Once the template completes: find the template in template folder. You can rename the zip file template 
and place it at the location: C:\Users\hpatel\OneDrive - Meridian\Documents\Visual Studio 2019\Templates\ProjectTemplates