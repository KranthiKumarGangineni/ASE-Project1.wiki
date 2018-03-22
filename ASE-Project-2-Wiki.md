Professor : YugYung Lee

WIKI Link: https://github.com/KranthiKumarGangineni/ASE-Project1/wiki/ASE-Project-2-Wiki

Team Member 1:

Name: Kranthi Kumar Gangineni

Mail Id: kgh68@mail.umkc.edu

Class Id : 6

Contribution: Mobile App Implementation, Recipe Page, Deploying App to mobile, Performance testing.

Team Member 2:

Name : Linga Sai Yuvesh Venketa Kotiala

Mail Id: lkbqc@mail.umkc.edu

Class Id : 14

Contribution: Mobile App Implementation, Show recipe page, usecase diagram, Deploying App to mobile

Team member3:

Name: Sree Naga Sayana

Class ID : 33

Mail ID: ssmbg@mail.umkc.edu

Contribution: Mobile App Implementation, Shopping page, Deployment of App to Smartphone, Created Wireframes and Mockups

Team member4:

Name: Hari Manasa Ganganagunta

Class ID : 5

Mail ID: hgq2v@mail.umkc.edu

Contribution: Mobile App Implementation, Map page, Wrote Unit Testing Cases, Done Unit Testing in Emulator and Mobile

***
Project Increment Phase 2
***

Created a recipe page, shopping page, showrecipes page, map page

1. **Show recipe page**                               
  We have created three different categories namely that will be displayed in the homepage
* Vegetarian
* Non-Vegetarian
* Others

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/MainUI.jpg)

Under which respective items will be displayed basing on the categories, for suppose in order to get the
chicken related items user needs to select non-vegetarian category and can check for the chicken
related items.
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/SelectRecipe.jpg)'



` // API call to get Recipes
    private void getRecipeDetails(String selectedRecipe) {
        // API Service
        String getURL = "https://api.edamam.com/search?q=" + selectedRecipe + "&app_id=0da1fc3a" +
                "&app_key=1e189e176e3f058fab55715279137a81&from=0&to=10";
        OkHttpClient client = new OkHttpClient();
        try {
            Request request = new Request.Builder()
                    .url(getURL)
                    .build();
            client.newCall(request).enqueue(new Callback() {
                @Override
                public void onFailure(Call call, IOException e) {
                    System.out.println(e.getMessage());
                }

                @Override
                public void onResponse(Call call, Response response) throws IOException {
                    final JSONObject jsonResult;
                    final String result = response.body().string();
                    try {
                        jsonResult = new JSONObject(result);
                        JSONArray convertedTextArray = jsonResult.getJSONArray("hits");
                        for(int itr = 0;itr<convertedTextArray.length();itr++){
                            JSONObject recipeHitsObj = convertedTextArray.getJSONObject(itr);

                            final JSONObject recipeObj = recipeHitsObj.getJSONObject("recipe");
                            final String recipeImageUrl = recipeObj.getString("image");
                            final Bitmap bitmap = BitmapFactory.decodeStream((InputStream)new URL(recipeImageUrl).getContent());
                            final String recipeName = recipeObj.getString("label");
                            final String recipeSource = recipeObj.getString("source");
                            final String recipeSourceURL = recipeObj.getString("url");
                            final Double peopleRecipeServes = (Double) recipeObj.get("yield");
                            final Double calories = (Double) recipeObj.get("calories");

                            System.out.println(recipeImageUrl);
                            final int iteratingInt = itr+1;

                            runOnUiThread(new Runnable() {
                                @Override
                                public void run() {
                                   /* ImageView image = new ImageView(getApplicationContext());
                                    image.setImageBitmap(bitmap);
                                    image.setPadding(0,0,0,20);
                                    shoppingLinear.addView(image);*/

                                   /*LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(shoppinglayout.getLayoutParams());
                                    TextView textView = new TextView(getApplicationContext());
                                    Drawable imgDrawable = new BitmapDrawable(bitmap);
                                    imgDrawable.setBounds(0, 0, bitmap.getWidth(), bitmap.getHeight());
                                    textView.setCompoundDrawables(null, imgDrawable , null, null);
                                    textView.setText(recipeName);
                                    textView.setTextColor(Color.parseColor("#FFBDBDBD"));
                                    shoppingLinear.addView(textView);*/

                                   System.out.println(recipeImageUrl);
                                    TextView txtView = findViewById(R.id.textView+iteratingInt);
                                    txtView.setText(Html.fromHtml("<strong>"+recipeName+"</strong><br/><br/>"));
                                    BitmapDrawable drawableLeft = new BitmapDrawable(getResources(), bitmap);
                                    txtView.setCompoundDrawablesWithIntrinsicBounds(drawableLeft, null, null, null);
                                    String linkText = "Recipe Source : <a href='"+recipeSourceURL+"'>"+recipeSource+"</a>";
                                    txtView.append(Html.fromHtml(linkText));
                                    txtView.setMovementMethod(LinkMovementMethod.getInstance());
                                    txtView.setVisibility(View.VISIBLE);

                                    txtView.setOnClickListener(new View.OnClickListener(){
                                        public void onClick(View v){
                                            Intent intent = new Intent(ShoppingScreen.this, RecipeScreen.class);
                                            try {
                                                Recipe recipe = new Recipe();
                                                recipe.setEmailId(emailId);
                                                recipe.setSourceName(recipeSource);
                                                recipe.setSourceURL(recipeSourceURL);
                                                recipe.setRecipeName(recipeName);
                                                recipe.setIngredientsArray((JSONArray) recipeObj.get("ingredientLines"));
                                                recipe.setBitmap(bitmap);
                                                recipe.setPeopleServes((int)Math.round(peopleRecipeServes));
                                                recipe.setCaloriePerServing((int)Math.round(calories/peopleRecipeServes));
                                                intent.putExtra("recipeObj", recipe);
                                            }catch (JSONException e){
                                                e.printStackTrace();
                                            }
                                            startActivity(intent);
                                        }
                                    });`



On click on Recipe Source the following page is displayed
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/SourceClick.jpg)
            
2. **Recipe page**                                 
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/MapButton.jpg)

onClick of rating bars the user can rate the recipe, the user can view the rating when ever he logs in as the data is stored in the database.
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/RatingsBar.jpg)

**Code snippet:**                                                              
`public boolean insertRecipeRating(String emailId,String recipeName, String sourceName, String rating) {
        SQLiteDatabase db = this.getWritableDatabase();
        ContentValues contentValues = new ContentValues();
        contentValues.put(RECIPE_RATING_COLUMN_1,recipeName);
        contentValues.put(RECIPE_RATING_COLUMN_2,sourceName);
        contentValues.put(RECIPE_RATING_COLUMN_3,emailId);
        contentValues.put(RECIPE_RATING_COLUMN_4,rating);
        // Inserting the Data, Return Type will be 'long'
        long result = db.insert(RECIPE_RATING_TABLE_NAME,null ,contentValues);
        if(result == -1) {
            //f Insert haven't happened properly, it will return a "long" value '-1'
            // as Output
            return false;
        }
        else {
            // If Insertion is Successful
            return true;
        }
    }`                                                

3. **Map page**                                                                                          
Map page allows the users to select a nearest supermarket based upon the current location.

Please find the screen shot below.
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/MapCurrentLocWith10SuperMarkets.jpg)

onClick on the marker of the nearest store, the marker displays the store name as shown below
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/MapPointingMarketOnClick.jpg)

On click on the store, we go to the navigation page.
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/MapNavigationClick.jpg)


` // Four Square API to fetch Nearby Locations`
            `String fourSquareURL = "https://api.foursquare.com/v2/venues/search?client_id=XUE5OHFJNUDACMIFWVF5XMCUFUKPSWXTBBTSO1PHBFL0BGDK&" +`
                    `"client_secret=Z0RUZIJ4W5M3YLFHDQRL1VL2WQWDJHYSPJKXO2SKFALLHU0U&v=20180223" +`
                    `"&limit=10&query=supermarket&ll="+myLocation.getLatitude()+","+myLocation.getLongitude();`
            `OkHttpClient client = new OkHttpClient();`
            `try {`
                `Request request = new Request.Builder()`
                        `.url(fourSquareURL)`
                        `.build();`
                `client.newCall(request).enqueue(new Callback() {`
                    `@Override`
                    `public void onFailure(Call call, IOException e) {`
                        `System.out.println(e.getMessage());`
                    `}`

                    `@Override`
                    `public void onResponse(Call call, Response response) throws IOException {`
                        `final JSONObject jsonResult;`
                        `final String result = response.body().string();`
                        `try {`
                            `jsonResult = new JSONObject(result);`
                            `JSONObject responseObj = jsonResult.getJSONObject("response");`
                            `JSONArray venuesArray = responseObj.getJSONArray("venues");`

                            `for(int itr = 0;itr<venuesArray.length();itr++){`
                                `JSONObject venueObj = venuesArray.getJSONObject(itr);`

                                `String venueName = venueObj.getString("name");`
                                `double venueLat = venueObj.getJSONObject("location").getDouble("lat");`
                                `double venueLong = venueObj.getJSONObject("location").getDouble("lng");`

                                `System.out.println(venueName+","+venueLat+","+venueLong);`

                                `// Latitude, Longitude setting in LatLng Class.`
                                `LatLng userLocation = new LatLng(venueLat, venueLong);`

                                `// Creating Marker with userLocation and a Title.`
                                `final MarkerOptions currentLocationMarker = new MarkerOptions()`
                                        `.position(userLocation)`
                                        `.title(venueName);`

                                `runOnUiThread(new Runnable() {`
                                    `@Override`
                                    `public void run() {`
                                        `// Always show the Marker by using Show Info Window`
                                        `mMap.addMarker(currentLocationMarker);`
                                    `}`
                                `});`

4.**Update page**
On click of update profile on shopping screen the following page is displayed
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/UpdateProfileFromShoppingShowRecipeScreens.jpg)

***
**Existing Services/REST API**                                               
**Edamam API:**                                                 
https://api.edamam.com/search?q=&quot; + recipeInput + &quot;&amp;app_id=0da1fc3a&quot;
+&quot;&amp;app_key=1e189e176e3f058fab55715279137a81&amp;from=0&amp;to=10

**Four Square API:**                                           
https://api.foursquare.com/v2/venues/search?client_id=L4T1TGLT2ZW1C2LGBQREAG3NR5SKTFNKSZLK
F33EA4MSIP2Z&amp;client_secret=RBYSK0MNC53HECMIX1OCXCH02HGKWUYELKS1QNPVHAILKLHE&amp;v=2018
0223&amp;limit=5&amp;ll=&#39;+ this.lat+&#39;,&#39;+this.lng+&#39;&amp;query=super market

***
**Class diagram**                       
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/UserStory2%20ClassDiagram.png)
**user stories**                                                                   
 ![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/Userstory.PNG)         
**use case diagram**                                               
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/UserStory2%20UseCase.png)
**Unit testing**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/Unittesting.png)
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/Unittesting-2.png)
**Test results**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/Testresults-1.png)
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/Testresults-2.png)
***
**Performance Testing**                                                        
**Login screen performance**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/LoginScreenPerformance.PNG)

**Recipe screen performance**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/RecipePerformance.PNG)

**Shopping screen performance**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/ShoppingScreenPerformance.PNG)

**Show recipe screen performance**                                          
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment2/Documentation/ShowRecipeScreenPerformance.PNG)

***
**Bibliography**
https://www.tutorialspoint.com/android/android_login_screen.htm
https://creately.com/app/
http://www.yodiz.com/blog/writing-user-stories-examples-and-templates-in-agile-methodologies/

***