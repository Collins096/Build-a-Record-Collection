# 🎵 Record Collection Manager (FreeCodeCamp Lab)

This project is a JavaScript-based record collection manager built as part of a FreeCodeCamp lab. It demonstrates working with nested objects, arrays, and conditional logic to update a music album database dynamically.

The record collection is stored as an object where each album is identified by a unique ID. Each album contains details such as albumTitle, artist, and tracks.

The updateRecords function updates, adds, or deletes properties based on the rules below.

## 🧠 Rules Implemented

- If value is an empty string, delete the given property from the album.
- If prop is not "tracks" and value is not empty, update or create the property.
- If prop is "tracks" and value is not empty:
  - If the album does not have a tracks property, create an empty array first
  - Then add the new track to the array

## 🚀 Full Code

```js
const recordCollection = {
  2548: {
    albumTitle: 'Slippery When Wet',
    artist: 'Bon Jovi',
    tracks: ['Let It Rock', 'You Give Love a Bad Name']
  },
  2468: {
    albumTitle: '1999',
    artist: 'Prince',
    tracks: ['1999', 'Little Red Corvette']
  },
  1245: {
    artist: 'Robert Palmer',
    tracks: []
  },
  5439: {
    albumTitle: 'ABBA Gold'
  }
};

const updateRecords = (records, id, prop, value) => {
  if (value === "") {
    delete records[id][prop];
  } else if (prop !== "tracks") {
    records[id][prop] = value;
  } else {
    if (!records[id].hasOwnProperty("tracks")) {
      records[id].tracks = [];
    }
    records[id].tracks.push(value);
  }

  return records;
};

💡 Key Concepts
Nested objects

Arrays inside objects

Dynamic property access

Deleting object properties

Conditional logic

Data mutation patterns in JavaScript