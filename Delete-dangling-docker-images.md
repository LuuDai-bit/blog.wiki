## Check available spaces in the server 
docker system df

## Destroy unused images
docker image prune

## Destroy build cache
docker builder prune -a