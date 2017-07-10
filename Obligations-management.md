> [Work-In-Progress]

FOSSology offers several features for managing different aspects of the Software clearing workflow, from License text management up to exporting all legal information found in the scanned source component. However, getting the most relevant information out of the Open Source text licenses like what it means in terms of **obligations**, **restrictions**, **risks** or **rights** can be a very complex and error prone task. The **"Obligations Management"** feature implemented in FOSSology can help you with this task. 

Maintaining obligations in the FOSSology system and linking them with the corresponding licenses makes it possible to export the **list of legal duties** according to the licenses found in a single component. The obligation text can be freely chosen by your legal department according to your own interpretation of the license text. In any case, getting a list of self-explanatory legal statements can save you a lot of time and effort during the clearing of your software component.

> Note: this feature is only accessible for FOSSology administrators.

#  Adding obligations

Using the menu `Admin->Obligation Admin->Add Obligation` you will access this form:

[[https://user-images.githubusercontent.com/11165188/27642496-3d835ea4-5c1f-11e7-96a7-6005f2ca9535.png]]

Here is an explanation of the different fields proposed in this page:
* **Active**: is the obligation in use? Can be set to "yes" or "no".
* **Obligation Topic**: the short name of the obligation like for example "Export list of Copyright Owners". Several obligations can shared the same short name, there is no character limitation for this field.
* **Type of Obligation**: four options are available "obligation", "restriction", "risk" or "right".
* **Obligation Text**: the complete description text for the obligation as defined by your legal department. This text must be unique across all obligations.
* **Optional: level of attention this obligation should raise in the clearing process**: depending on your interpretation of the license text, the obligation can be rated with different level of criticality, this field can help you classify the legal statements according to four colours "green", "white", "yellow" or "red".
* **Optional: does this obligation apply on modified source code?**: some license statement only concerns modification applied on the original version of the software. This field can be set to "yes" or "no".
* **Associated Licenses**: list of licenses this obligation applies on. The most commonly used licenses share equivalent statements like for example "Redistributions in binary form must reproduce the above copyright notice" from the 2-clause BSD license. Linking common obligation texts with several relevant licenses is the key to simplify obligations management in your clearing process.
* **Optional: comment**: add any further information to this obligation.
* **Text Updatable**: prevent obligations from being changed unexpectedly.

