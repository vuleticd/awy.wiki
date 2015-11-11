Awy is using Firebase database.
Installation, migration scripts and some admin tasks, will require manual entry of Secure Key from your Firebase database.

Installation,
- supply Firebase database (must be empty) and make sure you have access to Secure Key
- supply admin user details, modules run levels and global configuration.
- process will install Firebase security rules, and perform changes to database schema configured in modules, and save the global configuration provided.

- Firebase database url is publicly visible and it will be saved to core manifest file during the installation process ( by callback PHP script provided whihc should be deleted after installation ). 
- Security is implemented trough security rules and programing logic
 