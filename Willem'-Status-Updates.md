This page was created on 10/4/2017

Currently used libraries: 
react native elements
firebase

# 10/4/2017
Created rudimentary searching function pushed to wbeeson-wf3 branch. This is done by creating an array of data which will be taken from the database containing information for various listings. Each element in the array is an object representing one listing. All of these listings will populate the FlatView but whenever text is changed in the search bar above, the cells will be filtered. Each time text is changed, the raw array of data is searched and the listings containing the desired data will be pushed to a new array. After all the data in the raw array is searched and pushed to the new array, the new array is returned and is set to the WF3's state prop: filteredCellArray. The FlatList will re-render the ListingCell components whenever filteredCellArray is changed in anyway. This means whenever the raw array is searched and the new filtered results are returned, then the FlatView will re-render the new cells that should appear.

# 10/21/2017
Over the course of the week, added the ability to load Firebase data. Data is taken from the 'database' tab's json file. Listing cells are loaded from the json file. Currently only contains some test nodes. Firebase initialization, Fire.js, is kept somewhere else so, as to not allow anyone to use our API key. 