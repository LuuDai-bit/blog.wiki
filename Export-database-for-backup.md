Server:
docker exec -t blog_database_prod pg_dump -d blog_production -c -U postgres > backup_blog_prd_oct_25

Local (Choose the folder that we want to store backup)
scp <config ssh name>:backup_blog_prd_oct_25 ./

# If we want to import it to local machine
docker exec -i blog-postgres-1 psql -U postgres -d blog_development < ./backup_blog_prd_oct_25