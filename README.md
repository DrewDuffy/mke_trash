# mke_trash

This repository creates a docker image, queries the Milwaukee DPW website for the trash schedule, and outputs into JSON.

This was built to be used with a magic mirror and the MMM-JsonTable module.


## Deployment

To deploy this project run

```bash
  git clone git@github.com:DrewDuffy/mke_trash.git
  cd mke_trash
```

Set your address in docker-compose.yml
- ADDRESS=200 E Wells St, Milwaukee, WI 53202
- LAT=43.0416
- LNG=-87.9098

Build image and deploy
```bash
docker compose up -d
```
