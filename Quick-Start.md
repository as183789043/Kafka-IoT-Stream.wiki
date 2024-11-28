Welcome to the Kafka-IoT-Stream wiki!

##You Can Quick Build Environment by following step


```bash
git clone 
cd Kafka-IoT-Stream
docker compose up -d 
```
## You Can Check Kfaka UI
```
curl localhost:8080
```
## Create Topic
![image](https://github.com/user-attachments/assets/24a2322d-b8bc-4bb4-b698-4beec358a7d4)




## IF You Want Test  Producer and Consumer  Function
you will see the cousumer  termianl which  waited by topic  publish payload 
```bash
pip install -r requirements.txt
python consumer.py
## Another command line 
python procuder.py 
```

## Open the Web Application  and Produce Payload to brocast 
```bah
pip install -r requirements.txt #if you are not do this step in previous step
python app.py
python  procuder.py 
```


## Then You Can Connect Website
```
curl localhost:5000
```





