The need to express references to another object arises in multiple guises within the MAP. For example, in Holon Relationships whose "to- cardinality" is [0..1] or [1], we just want to store the reference to the related holon. Another frequent example is each holon's reference to its `HolonDescriptor`. 

_**How should we represent such references?**_

### Requirements
1. _**Support local references**_ -- i.e., to holons that reside in the SAME DHT as the referring holon.
1. _**Support foreign references**_ -- to holons that reside in a DIFFERENT DHT as the referring holon. Note that the different DHT does NOT necessarily imply different DNA. 
1. _**Support direct relationship targets**_ in these cases the Holon Reference is stored within the Holon's Entry (not in a Link)
1. _**Support SmartLink relationship targets**_ (i.e., SmartLinks) -- in these cases the Holon Reference is stored within a SmartLink.
1. _**Support typed references**_ -- allow the expected type of the referenced holon to be specified to support (at least, run-time) type checking
1. _**Support versioned references**_ -- where holons support semantic versioning, support the ability to update to new versions of holons per a _version_update_ policy.
1. **_Supporting external references is a NON-REQUIREMENT_** -- i.e, references to objects that are NOT holons should be handled in an app-specific manner.

## Design Considerations


#### Use ActionHash for Local References
EntryHashes are not guaranteed to be unique.

#### Use DnaHash + ActionHash for Foreign References
Under the assumption that the `DnaHash` is different for each DHT, even they are clones. Then `DnaHash` can identify the specific DHT within which the `ActionHash` can be resolved. The method for discovering and connecting to foreign DHT's identified by their DnaHash is TBD.

#### Versioned References

`ActionHash` is the identity that corresponds to a specific version of an entry. What if new versions have been created? Might we want to update the reference to refer to a new version of this entry? Must this decision always be mediated by human intervention, or are there circumstances where we might want to automatically update the reference to a new version. This could specified via a version update policy. Note, however, that the version update policy shouldn't vary on an instance level, so repeatedly storing the policy doesn't make sense.

It may make sense to store the `OriginalActionHash` as part of the `HolonReference`, but (I believe) the `OriginalActionHash` can always be determined from the Record the ActionHash references, so no need to store that in the reference either.

Automated version updates are likely to be a background task (their design is still pending), so there doesn't seem to be any requirement related to versioning that affects the current structure of HolonReferences.

#### Typed References

Since all independent objects are stored as holons in the MAP, the generic HolonReference type defined above can suffice to refer to _any_ type of object. This is very simple and flexible, but could lead to various kinds of errors. For example, when referring to a shared PropertyDescriptor via HolonReference, what if the type of the referenced holon is not PropertyDescriptor. These problems are similar to the issues encountered with dynamically typed vs. statically type programming languages. The advantage of statically types languages is that they can detect errors of this type at compile time vs. run-time. However, given the dynamic nature of the MAP, compile-time checking is not really an option. We_could_ define typed references and then check for type compatibility upon assignment by retrieving the referenced object and comparing its type, but this adds complexity and overhead to the updating transaction. A better option may be to defer such checking to validation functions. This approach favors the optimistic assumption that most of the time, the correct assignment happens.

Regardless of the timing and method of the type checking, the real question is whether the HolonReference should, itself, include a reference to HolonDescriptor that describes the type of Holon being referenced. Doing will give us freedom to experiment with different type-checking implementation strategies. Thus... for now, we will adopt the approach of referencing (via a url) the HolonDescriptor of the type expected by that reference.

## Proposed Solution
Adopt the _Holochain Resource Locator_ (hrl) style of expressing foreign references: `hrl://DNAHASH/ANYDHTHASH`
where,
     `DNAHASH` is the identifier for the hApp,
     `ANYDHTHASH` is the ActionHash within that happ for the desired object.

```
pub struct Hrl {
     happ_id : DnaHash,
     id : ActionHash
}

pub struct HolonReference {
     id : Hrl,
     descriptor : Hrl,
    
}
```