```
aws s3 cp skipto.min.js s3://cdn.disability.illinois.edu/content/ 
```

```
aws cloudfront create-invalidation --distribution-id E2WVDTDW1T9JCL --paths "/*"
```