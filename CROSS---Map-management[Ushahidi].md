#Map Management

Map Management is a module which in the CROSS. We use Ushahidi as our Map Management. Therefore, we have two goals needs to achieve.

1. Hack in Ushahidi platform, and add some functions which are required by us.
2. Contribute our branch back to Ushahidi_org.

#####Function Require:
1. Toggle can show process name
2. Can choose the process name When POST [MUST]
3. Can change toggle's layout 
4. Can distinguish report toggle with unreported toggle
5. Can show Volunteer's route [MUST]
6. Can show and distinguish many process and many volunteer
7. Can real time show volunteer's coordination [MUST]
8. Can connect with other modules which CROSS.

#####Develop
 Step 1. Install Platform.API 

 Step 2. Install Platform Client

 Step 3. Create a new branch

 Step 4. Develop

 Step 5. Push to OpenIDSM

 Step 6. Pull&Request to Ushahidi
 

#####Note[platform-client]

Hack in JS -> platform-client/app   ;   Hack in Html -> platform-client/server/www/templates

_platform-client/app/common/services/map.js_: Develop any about leaflet map function in this file.

* geojsonLayerOptions: Can show information when toggle popup -> data API were from backend file(GeoJSONCollection.php)

* getAngularScopeParams: Map will watch this function after get initial Scope. You can config your map default location here.

_platform-client/server/js folder_: bundle.js which is dynamic generated from all js file in app. Hence, don't touch it.

* If you want to know hot is it work: In index.html line 115.


#####Note[platform]

_platform/application/classes/Ushahidi/Formatter/Post/GeoJSONCollection.php_: Can define popup information in properties.




#####Reference
* [Platform V3 API](https://github.com/ushahidi/platform)
* [Platform Client](https://github.com/ushahidi/platform-client)
* [Platform pattern library](https://github.com/ushahidi/platform-pattern-library)
* [Crowdsourcing support system for disaster surveillance and response(CROSS)](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=6398817&tag=1)
* [LeafletMap Doc](http://leafletjs.com/)
* [Ushahidi Forums](https://forums.ushahidi.com/)
* [Ushahidi v3.x - Developer Guide](https://wiki.ushahidi.com/display/WIKI/Ushahidi+v3.x+-+Developer+Guide)
* [Develop branch by Jim(Platform.API)](https://github.com/OpenISDM/platform/tree/develop_Jim)
* [Develop branch by Jim(Platform Client)](https://github.com/OpenISDM/platform-client/tree/develop_jim)
* [MySQLWorkbench: Can watch Ushahidi's database](https://www.mysql.com/products/workbench/)