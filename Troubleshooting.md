# Troubleshooting

## Unable to log-in
If your client used to work and then you see guy with a hammer on loading page every time you try to start the game, then check if you use parameter **--fastlogin**. In short - just replace --fastlogin by smth like this:

`client.exe --autologin --login "xxx@gmail.com" --password mypassword`

For full explanation please read details about fastlogin option there [Main page](https://github.com/fedorovvl/tso_client/wiki/Main-info#startup-parameters)
