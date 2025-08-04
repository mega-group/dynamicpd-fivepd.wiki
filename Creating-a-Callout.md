# Creating Callouts
fivepd-json is the easiest way to make callouts on the fly.

To get started simply make your json file. Example: mycallout.json
I would recommend making it a unique json file name because there cannot be more of the same name.

You may also take note that server owners need to add your json file names into a `manifest.json` file so you should supply these to make it simple for them.

Here's the layout template for your json file. You'll have to keep reading to learn about what's optional, what the options are, and whatnot.

## Adding your callout to fivepd-json's callouts website
Fork: https://github.com/mega-group/fivepd-json/tree/gh-pages -> edit the callouts.json to include your callout (downloadURL, name, etc) then submit a pull request and wait! We supplied this in-case large websites fail to submit or recognize your callouts as acceptable to be on their website.

# JSON Layout

```json
{
  "shortName": "",
  "description": "",
  "responseCode": 2,
  "startDistance": 200f,
  "autoEnd": true,

  // Only one of the two below should be used. Leave both empty for a random spawn location.
  "location": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },

  "locations": [
    {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    }
    // Add more if needed
  ],

  "pedModel": "", // ONLY IF YOU ARE NOT USING THE "SUSPECTS" ARRAY
  "weapon": "", // ONLY IF YOU ARE NOT USING THE "SUSPECTS" ARRAY
  "behavior": "", // ONLY IF YOU ARE NOT USING THE "SUSPECTS" ARRAY
  "vehicleModel": "", // ONLY IF YOU ARE NOT USING THE "SUSPECTS" ARRAY
  "heading": 0.0, // ONLY IF YOU ARE NOT USING THE "SUSPECTS" ARRAY

  "suspects": [
    {
      "pedModel": "",
      "weapon": "",
      "vehicleModel": "",
      "heading": 0.0,
      "behavior": ""
    }
    // Add more suspects if needed
  ],

  "victims": [
    {
      "pedModel": "",
      "heading": 0.0,
      "weapon": "",
      "animation": ""
    }
    // Add more victims if needed
  ]
}
```
This will change as fivepd-json gets more features

Changes to fivepd-json may also break callouts so keep that in mind.