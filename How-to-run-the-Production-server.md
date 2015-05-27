``# Benedict

## **Server Stuff**

To restart the rails server:  
sudo service nginx restart  

To restart the python server:  
lsof -i :8888  
kill -9 (the process that was on that port)  
python tornado_server.py &  

To reset all assets:  
rvmsudo rake assets:clobber  
rvmsudo rake assets:precompile  


