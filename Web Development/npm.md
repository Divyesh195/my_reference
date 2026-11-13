# NPM

### 1. Fixing vulnerabilities in node packages.

#### Inspect the report—especially the critical and high findings—and see the affected package, vulnerability path, and whether a fix is available.
```
npm audit
```

#### This shows what npm would change without modifying your project
```
npm audit fix --dry-run
```

#### If the proposed changes look reasonable
```
npm audit fix
npm test
```


