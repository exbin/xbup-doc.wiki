# Format: Metadata

Some of the metadata are very typically used. TODO 

## File Metadata

Information about the origin of the file will be used to demonstrate the basic combining abilities of the protocol. While in standard formats that information is coded differently each time, in essence, under the rules of protocol XBUP it should be possible to use the same group of blocks to represent this data in any file. This would allow for example, even if it is not known the importance of further data in the file, at least identify the author and which program was used for its creation. Of course, including such information is optional.

This type of data should include the following areas:
* Who - Information about the entity that created the file. Can be for example a person or computer. In the case of a person there might be possible to include other information than just the name such as residence, more accurate identification, information about appearance, age and more…
* When - Of course it is possible to store time when the file was created, or maybe event how long did it take. It seems appropriate to combine this information with the history of the changes.
* How - It is possible to include information about how the file was created. For example, camera shots could describe optical options, or for text document, there can be stored the name of the program and so on. In addition to used tools, it should be possible to represent other terms and conditions under which the file was created. For example for photograph information such as length of exposure, cloud covering, angle and global position. For some inspiration try to look at EXIF technology.
* Identification - In addition to the file name there can be assigned various kinds of identification marks. For example ISBN for literary works.

It is also possible to include full list of performed modifications.

Another related area is about property rights, or authorized use of the product.

Related parts [Personal Information](Format-Social-Person), [Conditions](Format-Physical-Conditions), [Used Tools](Format-Misc-Tools).
