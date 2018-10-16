# Tools to Development
To start contributing to the DyCon page we must have these tools installed
- [Visual Studio Code](https://code.visualstudio.com/docs/setup/setup-overview) Plugins the visual Studio: 
  * [Markdown all in one](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one) 
  * [Markender](https://marketplace.visualstudio.com/items?itemName=mjwsteenbergen.markender)
- [Jekyll](https://jekyllrb.com/docs/installation/)
- [Dropbox](https://www.dropbox.com/es_ES/install)


# Type of Contents
There are three types of content that can be done for the computational platform
- **MATLAB Tutorials**: It is a code with comments that explain step by step the commands that are executed. Its purpose is the reproduction of the numerical results obtained.
- **Posts**: Informative material with mathematical curiosities about our research. They must contain very few formulas and be abstract in nature. This content is intended as a gateway to the DyCon portal, since it will be shared on social networks.
- **Documentation of the function**: the documentation of the function is included in the software development. It has a description component of the general characteristics of the function that must be documented and also the creation of a mini tutorial where the function is seen in operation.


# Steps to create MATLAB Tutorial.
1. Receive a github card with the assigned task

![](https://image.ibb.co/bQnYzU/Captura_de_pantalla_2018_10_08_16_13_50.png)

2. Identify Workpackage and numeration of this task
In this case, 
  - Workpackage is WP01
  - Tutorial numeration is P0001


3. You must work on a **LOCAL COPY** of the Dycon-Project shared folder. Entry in MATLAB and put yourself in folder `Dycon-project/source_code`. Add the all folder of this path.

![](https://image.ibb.co/cPQowL/AddPath.gif)

 Also create folder named `'tutorials/WP01_xxxx/P0001_xxxx/'`. This will be your working folder.

![](https://image.ibb.co/hF3LDp/Captura_de_pantalla_2018_10_08_16_26_35.png)

4. In your working folder you should create a `xxxxxx.m` file, with any name. It is important that there is only one file. If you have other sub-functions you should store them in a sub-folder called 'functions'

5. Convert MATLAB-file to *.md. Use next command to conversion: `examples2blog('WP01','P0001','user','Jesus')`. Change Jesus by your User.
You need open examples2blog.m. In MATLAB console type:
```
open examples2blog
```
![](https://image.ibb.co/iykowL/Configexample.gif)
You need insert your configuration in `examples2blog.m` file.
```matlab
case 'YourName'
       path_source        = '$PATH_FOLDER/Dycon-Project/source_code'
       path_documentation = '$PATH_FOLDER/Dycon-Project/source_code_web'
```

$PATH_FOLDER must be change by the path where is your `Dycon-Project` folder. Remember not to work in the Dropbox folder.

6. Web Visualization. Go to the terminal with command:
```cd Dycon-project/source_code_web/```
And execute server  with 
```jekyll server``` 
Last, you go to web browser (Google Chrome,Safari,Firefox), and entry in: [http://localhost:4000/dycon-platform-documentation/](http://localhost:4000/dycon-platform-documentation/). 

### Posible Problems
If you have any problem with  `jekyll server` command, you can copy the follow lines in your terminal. You must be in dir `$PATH_FOLDER/Dycon-Project/source_code_web`
```
sudo gem install unicode_utils
sudo gem install jekyll-paginate
sudo gem install jekyll-scholar
```

# Steps of the Post creation.

# Steps for creating the documentation of functions