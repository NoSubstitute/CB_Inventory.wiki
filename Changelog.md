2021-02-03
Added extra column in _UpdateCBs_, for notes or extra data. Will not be included when updating CBS.

Removed unnecessary columns in _DeprovisionCBs_, as only serial and deprovision reason is relevant. Adjusted script accordingly.

Moved OS Version column to H in _Devices_, so that data in column G (_Most Recent Users_) can easily be included when copying to _Dislocated_. Adjusted script accordingly.

Added column G (_Most Recent Users_) to _Dislocated_ from which the userOU is extracted, instead of from E (User). Adjusted script accordingly.

Adjusted _FindUserOUs_ script to log userOU to column B (_Org Unit Path_) in _Located_, as the old OU is irrelevant.
Also adjusted _FindUserOUs_ to find and add the fullName of _Most Recent Users_ and put that into _AssetID_ in _Located_.
