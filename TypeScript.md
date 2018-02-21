## nodemon과 ts-node를 이용해 파일 변경을 감지하려면

```bash
nodemon --watch 'src/**/*.ts' --ignore 'src/**/*.spec.ts' --exec 'ts-node' src/index.ts
```