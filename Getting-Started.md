# Getting Started with Mail-GO
You will find that setting up Mail-GO will be quite easy, as long as you know how to use bash/shell and Docker.

## Part 1: Preparing your Server and Configurations.
Before you can pull Mail-GO into your VPS, you will need to make sure you have the correct software installed.

### Prerequisites
* Docker CE and Docker Compose
> Mail-GO is designed to run in a docker container so it can easily run while you do other things on your server.
* Git
> You'll specifically need Git to allow you to easily pull the latest copy of Mail-GO.
* Nano (Or any File Editor)
* SendGrid Account

And that's all you need to begin setting up Mail-GO, and it can be done in 3 steps.

### Step One: Pull an edition of Mail-GO.
Mail-GO is now ready to be pulled into a directory of your choice, we recommend giving Mail-GO it's own directory.

Mail-GO has two editions. The unofficially maintained edition which is almost always stable (RiiConnect24) and the default edition that is officially maintained and has full support to our abilities (Disconnect24).
> Warning: Although we provide support for the RiiConnect24 version of Mail-GO, support may not be promised as modifications may have been made by RiiConnect24 that we did not intend or document fully.

To clone Mail-GO, simply "cd" into an empty directory and _one_ of the following commands below:

* Disconnect24 (Recommended):
`git clone https://github.com/Disconnect24/Mail-Go.git`
* RiiConnect24 (Specifically for RC24 use, not recommended.):
`git clone https://github.com/RiiConnect24/Mail-Go.git`

Now that you have your Mail-GO version pulled (assuming you've selected the Disconnect24 version.), you are now ready to configure it.

