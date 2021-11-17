In this two-week milestone, you will be developing and enhancing a powershell script that you will leverage to create and customize both linked and full clones.


Write a powershell script that prompts a user for all parameters required to create a linked clone.  Alternatively read these values from a configuration file.  These parameters should include the following:
- your vcenter hostname or ip
- the base vm name (what you want to clone)
- the destination vm name
- linked or full clone
    - Note, a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone).  This is ideal for "live systems" that have a base snapshot in them like Server 2019 or vyos.
    - A linked clone from the "Base" snapshot
- the esxi server on which this clone is to run
- the datastore where the clone should be stored
- You should fail gracefully and let the user know if any parameters are in error.

