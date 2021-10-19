Documentation

Start of explaining how the BB DIY data science toolkit has been designed in vue.js v2

Looking at using https://github.com/storybookjs/storybook

videos https://www.youtube.com/playlist?list=PLNaKqNNZpYPNBA9rN-E34CFWu_3rPdy9p


INSTALLATION
=============

The BB Data science toolkit start by installing PeerLink

Create a new directory on a computer

Install peerlink
-----------------

git clone https://github.com/DaMaHub/peerlink.git

cd peerlink 

npm install

npm run start   // the server and secure web socket will be live

(full setup info at https://github.com/DaMaHub/peerlink )

Next the data source(s) need to be described before entering the network.

Install the network library
---------------------------

git clone https://github.com/DaMaHub/networklibrary.git

cd networklibrary

npm install

npm run electron:serve  or npm run serve

(full setup info at https://github.com/DaMaHub/networklibrary )

Next we can now connect and use the data:

Install the BB Data Science toolkit
-------------------------------------

git clone https://github.com/healthscience/diyhstoolkit

cd diyhstoolkit

npm install

npm run electron:serve  or npm run serve


Setting up a network experiment
=================================