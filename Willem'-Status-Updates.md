This page was created on 10/4/2017

Currently used libraries: 
* react native elements
* react navigation
* firebase
* react-native-fetch-blob
* (Not yet done, don't quite understand it) Linked RCTCameraRoll library. See: https://facebook.github.io/react-native/docs/cameraroll.html for more details.

# 10/4/2017
Created rudimentary searching function pushed to wbeeson-wf3 branch. This is done by creating an array of data which will be taken from the database containing information for various listings. Each element in the array is an object representing one listing. All of these listings will populate the FlatView but whenever text is changed in the search bar above, the cells will be filtered. Each time text is changed, the raw array of data is searched and the listings containing the desired data will be pushed to a new array. After all the data in the raw array is searched and pushed to the new array, the new array is returned and is set to the WF3's state prop: filteredCellArray. The FlatList will re-render the ListingCell components whenever filteredCellArray is changed in anyway. This means whenever the raw array is searched and the new filtered results are returned, then the FlatView will re-render the new cells that should appear.

# 10/21/2017
Over the course of the week, added the ability to load Firebase data. Data is taken from the 'database' tab's json file. Listing cells are loaded from the json file. Currently only contains some test nodes. Firebase initialization, Fire.js, is kept somewhere else so, as to not allow anyone to use our API key. 

# 11/6/2017

From the last update, I've done some fine-tuning of the styling of wf3 to look more appealing. Paco is currently doing his own stuff with it in order to integrate the work he's been doing. I have also added the feature where only 20 listings are shown at a time. When the scroll view reaches the end, it will load 20 more, or however many listings are left on the database for that section. I have not had a chance to test this out because that would require me to manually add 20+ JSON nodes to the database. Thus, I have waited to test this feature until I have incorporated the listing creation page, which I have done over the past 3 days. It allows the user to write a title, description, price, choose listing type, choose to show their email and phone number, or enter an alternate email address and phone number. With all of this information, a listing is created and pushed to the database in the correct directory. However, I currently do not have the ability to upload images just yet. I am currently working on the React Native CameraRoll API which will take some learning to get used to. As of 9:41AM, I have not began investigation on CameraRoll but will start immediately when I finish writing this. Now that the listing creation page has been created with a basic interface, I can now test the feature of loading 20 listings before having to load more. 