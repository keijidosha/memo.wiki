
## Tips

* Docker で swagger の yaml ファイルを HTML に変換。  
  ```
  docker run --rm -it -v /vagrant:/vagrant redocly/redoc sh
  redoc-cli bundle xxx-api.yaml
  ```