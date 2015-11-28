In your application, either add or edit the file named `.env` and add the following:

```
S3_BUCKET=my_bucket
S3_KEY=abcd1234
S3_SECRET=1234abcd
```

The above is currently only necessary if you are [using S3](https://github.com/swattr/swattr/wiki/AWS-S3) for storing uploads.

> NOTE: It's generally a bad idea to commit your `.env` file since they may contain sensitive information.