We recommand deploying EBWeb using docker. The pre-built EBWeb images can be downloaded from [EBWeb Github Packages][].

```
docker pull ghcr.io/sagan/ebweb:v1.2.18
```

# Deployment

To run the EBWeb docker image, you need to mount the follow volumns:

- `/usr/src/app/config.js` : The main config file.
- `/usr/src/app/data-dicts` : The dicts data dir.

E.g.:

```
docker run -d --name ebweb-oss --restart=unless-stopped \
 -v /root/ebweb/data-dicts:/usr/src/app/data-dicts \
 -v /root/ebweb/config.js:/usr/src/app/config.js \
 -p 0.0.0.0:3000:3000 \
 ghcr.io/sagan/ebweb:latest
```

Then access the EBWeb at http://localhost:3000/ .

See below for how to prepare the "data-dicts" dir and config.js file.

## The data-dicts dir

Put all your EPWING dictionaries files here. E.g.:

```
data-dicts/
|---岩波書店·広辞苑第六版/
|------CATALOGS
|------KOJIEN/
|------FUROKU/
|---NHK日本語発音アクセント辞典/
|------CATALOGS
|------NHKACT/
```

## config.js file

See [config.sample.js][] for sample. You can just copy the sample config file to `config.js` and then modify it.

Basically, modify the "DICTINFO" to your actual dicts info. E.g.:

```
DICTINFO: {
  audioDict: "NHK日本語発音アクセント辞典",
  //audioDictEn: "研究社新英和中辞典",
  //kannjiDict: "学研漢和大字典",
  dicts: [
    {
      name: "広辞苑第六版",
      id: "広辞苑",
      alias: "",
      gaijiMap: "KOJIEN.json",
    },
    {
      name: "ＮＨＫ　日本語発音アクセント辞典",
      id: "NHK日本語発音アクセント辞典",
      alias: "発音",
      gaijiMap: "",
    },
  ]
},
```

`DICTINFO.dicts` is the array of all dicts that exists in the "dicts" dir,
each one is a object that has following properties:

- `id`: The dict id. Used in the url and some other places. You name it.
- `alias` : The short name used in dicts navigation bar. You name it.
- `gaijiMap` : (optional) The gaiji mapping file of this dict, must be a filename that exists in [GAIJI][] dir of EBWeb repository.
- `name` : The "real name" of dict epwing subbook.

EBWeb will output the "real name" list of all dicts in `data-dicts` dir when started,
run `docker logs ebweb` to check:

```
> ebweb@1.2.18 start
> node index.js

dicts ["広辞苑第六版","付属資料","ＮＨＫ　日本語発音アクセント辞典"]
```

Some features use third-party (free) APIs. For these features to work, you must configure the credentials of
these APIs in config.js. See below for details.

## Config references

All config items are string type unless otherwise stated.

- `DICTINFO.audioDict` : The dict id of the default pronunciation dict.
  Required by the "単語発音" feature.
- `DICTINFO.audioDictEn` : The dict id of the pronunciation dict for English dicts.
- `DICTINFO.kannjiDict` : The dict id of the kanji dictionary, used by the "漢字情報・筆順" feature.
- `YAHOO_APPID` : The app id of [Yahoo Japan テキスト解析 Web API][].
  Required by "振り仮名"付け, "日本語形態素", "日本語分析・翻訳・ほか" features.
- `IBM_CLOUD_APIKEY` : The api key of [IBM Watson Language Translator API][].
  Required by "日本語分析・翻訳・ほか - 翻訳", "ネット上の解釈 - 翻訳ツール" features.
- `GOOGLE_SEARCH_API_KEY` & `GOOGLE_SEARCH_API_ENGINE` : The api credentials of [Google Custom Search JSON API][].
  Required by "ネット上の解釈 - Google" feature.
- `GAPI_CLIENTID` & `GAPI_KEY` & `GAPI_SECRET` & `GAPI_SCRIPT` : The Google API credentials.
  Required by "クラウド(同期)" feature.

[EBWeb Github Packages]: https://github.com/sagan/EBWeb/pkgs/container/ebweb
[config.sample.js]: https://github.com/sagan/EBWeb/blob/master/config.sample.js
[GAIJI]: https://github.com/sagan/EBWeb/tree/master/GAIJI
[Yahoo Japan テキスト解析 Web API]: https://developer.yahoo.co.jp/webapi/jlp/
[IBM Watson Language Translator API]: https://cloud.ibm.com/apidocs/language-translator
[Google Custom Search JSON API]: https://developers.google.com/custom-search/v1/overview
