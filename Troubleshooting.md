# Troubleshooting


## Unable to log-in
![image](https://user-images.githubusercontent.com/12595739/222898737-d014f8b6-3a72-43c5-88ed-a1156fd5b61b.png)

Problem: your client used to work and now you see guy with a hammer every time you try to start the game

Solution: Most common reason for that is parameter **--fastlogin**. In short - just replace --fastlogin by smth like this:

`client.exe --autologin --login "xxx@gmail.com" --password mypassword`

For full explanation please read details about fastlogin option there [Main page](https://github.com/fedorovvl/tso_client/wiki/Main-info#startup-parameters)
