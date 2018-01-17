## Requirements
- [Required software](http://docs.chassis.io/en/latest/quickstart/#prerequisites) to run Chassis.
- [Global installation](https://www.npmjs.com/get-npm) of Node.js and NPM.
- [Global installation](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx) of Composer.

## Step 1: Install Chassis
1. Install Chassis according to [the instructions](http://docs.chassis.io/en/latest/quickstart/#installing).
2. Install the [Chassis Memcache extension](https://github.com/Chassis/memcache).

## Step 2: Clone the repository
1. Change directories into the `content` directory of your Chassis install.
2. Use `git clone --recursive git@github.com:humanmade/hm-platform.git` to pull down the code into your `content` directory.

## Step 3: Build the project
From the root of the `hm-platform` directory, run the `./build-script` Bash script.

## Step 4: Require the bootstrap file
Open the `local-config.php` file of your Chassis install, and place this line inside of it: `require_once dirname( __FILE__ ) . '/content/hm-platform/load.php';`.

## Step 5: Done!