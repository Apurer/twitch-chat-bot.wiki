### Go package not updating to the latest commit
#### Solution:

* Get latest commit id - it can be any branch:![commit id example image](https://i.imgur.com/8hQloWK.png)
* Assemble go get command with target repository and addition of @your_commit_id
* Example of full command: `go get -u github.com/Apurer/twitch@bc446e527ec0d527d1626859d70e7ab657f01f09`


