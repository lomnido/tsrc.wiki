For official wiki of 'tsrc', please see [official tsrc repository](https://github.com/your-tools/tsrc).

# What is new and unreleased

## In short

Manifest is in the center of the interest.

## In detail

### New command

`tsrc manifest` is now available for the purpose of:

* print the full details about Manifest
* can be used to change Manifest's branch by command

### New considerations

New consideration for displaying 'tsrc' status information is here.

#### Deep Manifest

Is own Manifest's repository, which is part of the Workspace.

While adding Manifest's own repository into the Workspace is considered ordinary, the 'tsrc' can now use this data in order to compare Workspace's repositories description (sha1 or branch name optionally with tag) with current data from Manifest repository's Manifest file. And display such data in convenient way in order to be easily compared. This can be seen using `tsrc status`.

Deep Manifest's description (if enabled) is displayed in square brackets right after Workspace repository destination.

Such square brackets should evoke some kind of block that unpacks from Manifest. If such Manifest contain Manifest's repository, this unpacking is represented as additional sign of '='.

#### Future Manifest

Is Manifest that will be synced on next `tsrc sync` considering no further options will be provided.

When we are in process of preparation to new release that consists of few repositories, we may want to se what will happen before calling the `tsrc sync`. For this reason there is Future Manifest feature.

If not disabled, Future Manifest will only comes to consideration when we have change the branch of Manifest by `tsrc manifest --branch <new_branch_name>`. Again the Future Manifest will compare current Workspace's repository descriptions with descriptions from Future Manifest repository's Manifest file. This comparison will be seen by `tsrc status` where comparison will be done in cyan round brackets located on the place where repository description is. This comparison itself will be displayed as "<<" or "==" meaning change or equality respectively.

#### Leftovers

Ahhh, and what about repository records that does not correspond to those currently in the Workspace? Yes, it will be displayed. We call them leftovers. Deep Manifest can have leftovers as well as Future Manifest can have them too.

Deep Manifest's leftovers are displayed by purple color and (if there are some they) only comes after current the Workspace repositories.

Future Manifest's leftovers are displayed by cyan color and (if there are some they) only comes after Deep Manifest's leftovers.

#### Manifest Marker

If not disabled, Manifest repository will be marked in `tsrc status` command by "~~ MANIFEST", so it can be seen from distance where in the Workspace the Manifest's repository is.

### New `tsrc status`

Using new considerations, we can introduce new set-out of status table like:
![status_table](https://github.com/lomnido/tsrc/assets/135008914/1d12c57e-c228-48e6-b082-76d8fb302bdb)


