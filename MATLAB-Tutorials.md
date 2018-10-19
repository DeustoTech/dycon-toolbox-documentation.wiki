 # Steps to create MATLAB Tutorial.
### 1. Receive a github card with the assigned task

![Github Card](https://image.ibb.co/bQnYzU/Captura_de_pantalla_2018_10_08_16_13_50.png)

### 2. Identify Workpackage and numeration of this task
In this case, 
  - Workpackage is WP01
  - Tutorial numeration is P0001


### 3. Add MATLAB folders
You must work on a **LOCAL COPY** of the Dycon-Project shared folder. Entry in MATLAB and put yourself in folder `Dycon-project/source_code`. Add the all folder of this path.
<kbd>![](https://image.ibb.co/cPQowL/AddPath.gif)</kbd>
 Also create folder named `'tutorials/WP01_xxxx/P0001_xxxx/'`. This will be your working folder.
<kbd>![](https://image.ibb.co/hF3LDp/Captura_de_pantalla_2018_10_08_16_26_35.png)</kbd>

### 4. Create your MATLAB file
In your working folder you should create a `xxxxxx.m` file, with any name. It is important that there is only one file. If you have other sub-functions you should store them in a sub-folder called 'functions'.

### 5. Convert MATLAB-file to *.md

Use next command to conversion: `examples2blog('WP01','P0001','user','Jesus')`. Change Jesus by your User.
You need open examples2blog.m. In MATLAB console type:
```
open examples2blog
```
![](https://image.ibb.co/iykowL/Configexample.gif)

You need insert your configuration in `examples2blog.m` file.
```matlab
p = inputParser;
     
addRequired(p,'WP')
addRequired(p,'number')
addOptional(p,'user','Jesus')
     
parse(p,WP,number,varargin{:})
    
user = p.Results.user;
     
switch user
   case  'Jesus'
      path_source        ='/Users/jesusoroya/Desktop/Dycon-Project/source_code';
      path_documentation ='/Users/jesusoroya/Desktop/Dycon-Project/source_code_web';      
   case 'Umberto'
      path_source .      ='/home/umberto/Desktop/Dycon-Project/source_code';
      path_documentation ='/home/umberto/Desktop/Dycon-Project/source_code_web'; 
   case 'YourName'
      path_source        = '$PATH_FOLDER/Dycon-Project/source_code'       % <== your path folder
      path_documentation = '$PATH_FOLDER/Dycon-Project/source_code_web'   % <== your path folder
end

```

$PATH_FOLDER must be change by the path where is your `Dycon-Project` folder. Remember not to work in the Dropbox folder.

### 6. Web Visualization
Go to the terminal with command:
```cd Dycon-project/source_code_web/```
And execute server  with 
```jekyll server``` 
Last, you go to web browser (Google Chrome,Safari,Firefox), and entry in: [http://localhost:4000/dycon-platform-documentation/](http://localhost:4000/dycon-platform-documentation/). 

##### Posible Problems
If you have any problem with  `jekyll server` command, you can copy the follow lines in your terminal. You must be in dir `$PATH_FOLDER/Dycon-Project/source_code_web`
```
sudo gem install unicode_utils
sudo gem install jekyll-paginate
sudo gem install jekyll-scholar
```
### 7. Load in your work in Github card.

Entry in details of your Github card 
<kbd>
![Card Github](https://serving.photos.photobox.com/25538429aa50de3afe282b9736c812065a6377e60c62a0ff71fd6e74c48902549c0abf6e.jpg)
</kbd>

A new window will open with all the information about that task. In that window you must upload your .zip file in a comment.
<kbd>
![Upload 1 File Zip](https://serving.photos.photobox.com/89756771f4866fe3cfc29450177a00d16051f20ca419847f5b5c90bfe21b59d68a31ff78.jpg)
</kbd>
You can see your comment in follow picture.
<kbd>
![Comment your file Zip](https://serving.photos.photobox.com/76241300707549999c763fd3dbfc89de0f550644ef9fadc50ebacb68f7f64383772161bd.jpg)
</kbd>
# Then your work is over. Congratulations!!!!.