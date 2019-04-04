Welcome to the emo-recog-server wiki!

To get Classification result,
First to need to make sure you have all the library installed, use requirement.txt for dependency information.
Make sure you have download the fdnn.h5 and vggish_model.ckpt from google drive and put them under the same directory like other python files.
After you check that you've installed all the libraries, you can simply call the function 'predict' in script fdnn.py
the parameter is the file address of the input audio
The output of the function is the classification result in json format.


**Running the Server**

0. Clone this repo and install required packages with `pip install -r requirements.txt`
1. Run `python server.py` to start up the server. Server is now listening on port 7000 of your host machine. 

IP to use of the Design Showcase is 3.18.32.89. 