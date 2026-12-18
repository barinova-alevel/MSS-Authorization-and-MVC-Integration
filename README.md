### MSS Authorization and MVC Integration

- Create an empty MSS basket based on an existing example.
- Configure the associated client, resource, and scopes.
- Secure all controllers in the MSS catalog following the provided code example.
- Create two controllers:
  - One BFF (Backend-for-Frontend) controller.
  - One standard MVC controller.
- Implement three test endpoints:
  - Two endpoints in the BFF controller, one of which allows anonymous access.
  - One endpoint in the standard MVC controller, protected by authorization.
- Verify authorization and anonymous access behavior when running the MVC application.

#!!!!!SETUP STEPS!!!!!
1) Execute command below in your terminal
docker network create -d bridge --subnet 192.168.0.0/24 --gateway 192.168.0.1 dockernet

2) Update host file on your PC 
   like this instruction https://www.nublue.co.uk/guides/edit-hosts-file/#:~:text=In%20Windows%2010%20the%20hosts,%5CDrivers%5Cetc%5Chosts.
   
Need to path these lines

    127.0.0.1 www.alevelwebsite.com
    0.0.0.0 www.alevelwebsite.com
    192.168.0.1 www.alevelwebsite.com

#docker
docker-compose build --no-cache

docker-compose up

#Add-Migration
dotnet ef --startup-project Catalog/Catalog.Host migrations add InitialMigration --project Catalog/Catalog.Host

#Update-Migration
dotnet ef --startup-project Catalog/Catalog.Host database update InitialMigration --project Catalog/Catalog.Host

#Remove-Migration
dotnet ef --startup-project Catalog/Catalog.Host migrations remove --project Catalog/Catalog.Host -f
