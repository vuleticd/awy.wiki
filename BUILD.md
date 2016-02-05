
```bash
// Assumes TRACEUR_DIR and AWY_DIR are sibling folders


// PRODUCTION WITH BUNDLE

cd TRACEUR_DIR
// COMPILES EVERY FILE from ES6 to ES5 System.register format, with module names 
./traceur --dir ../AWY_DIR/app/ out/app1/ --modules=instantiate --moduleName true --experimental
// COPY EVERYTHING TO AWY
cp -r out/app1/ ../AWY_DIR/es5/
cd AWY_DIR
// CREATE THE BUNDLE FROM app1/ files, deleting the app/db.js if found
php -f bundle.php



// PRODUCTION WITHOUT BUNDLE

// cd TRACEUR_DIR
// COMPILES EVERY FILE from ES6 to ES5 System.register format, anonymous for  
// ./traceur --dir ../AWY_DIR/app/ out/app/ --modules=instantiate --experimental
// COPY EVERYTHING TO AWY
// cp -r out/app/ ../AWY_DIR/es5/
// cd AWY_DIR
// minimize app/ files
// php -f compile.php

```

