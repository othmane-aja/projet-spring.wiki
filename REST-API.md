# Backend REST API parameters
* `/signup` GET or POST : username password email
* `/signin` GET or POST : username password
* `/home` GET :
* `/topic` GET : id
* `/topic` POST : title description icon cover
* `/post` GET : id
* `/post` POST : title type_content topic

if type_content = invitation : location date (dd/mm/yyyy) description

if type_content = text : text

if type_content = image : image

* `/jointopic` POST : idtopic
* `/searchtopic` GET : topic
* `/user` GET : id
* `/comment` POST : post=id & comment=text