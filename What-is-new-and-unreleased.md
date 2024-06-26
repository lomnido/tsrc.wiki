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

Ah, and what about records that does not correspond to those currently in the Workspace? Yes, they will be displayed too. We call them leftovers. Deep Manifest can have leftovers as well as Future Manifest.

Deep Manifest's leftovers are displayed by purple color and (if there are some they) only comes after current the Workspace repositories.

Future Manifest's leftovers are displayed by cyan color and (if there are some they) only comes after Deep Manifest's leftovers.

#### Manifest Marker

If not disabled, Manifest repository will be marked in `tsrc status` command by "~~ MANIFEST", so it can be seen from distance where in the Workspace the Manifest's repository is.

### New `tsrc status`

Using new considerations, we can introduce new set-out of status table like:
![status_table__LM_DM_FM_GD](https://github.com/lomnido/tsrc/assets/135008914/b415d4ce-0c96-4f1d-bc09-9a42209d43db)

Previous `tsrc status` only display fields with green background from only the first line. All other options are newly implemented.

Legend:
* Fields with green background are related to current Workspace repositories.
* Fields with purple background are related to Deep Manifest or Manifest itself alone.
* Fields with cyan background are related to Future Manifest
* Fields with white background are empty, but still the explanation or description can be interesting.

This table is adhering colors as much as possible, while reasonably aggregating common states and options.


### Added paramters

#### `tsrc status`

* '--no-dm': disable Deep Manifest related stuff to display
* '--no-fm': disable Future Manifest related stuff to display
* '--no-mm': disable Manifest Marker to display
* '--same-fm': disable always updating Future Manifest's file if possible. This means to allow using buffered version. This can speed-up processing of command.

#### `tsrc sync`

* '--no-update-config': when new version/branch of Manifest does not have same Groups defined, it can cause a problem. Thus by default such Groups are updated to config. Using this option such operation will be disabled, so you can expect error if there is some problem with Groups. This option only takes effect when '--no-update-manifest' is not provided.
* '--ignore-missing-groups': when there are some Groups provided with '--groups' and some (if not all) are not found in new version/branch of Manifest, it gets silently ignored and synchronization will try to complete simply without them.

#### Added config file item

* 'manifest_branch_0': in conjunction with 'manifest_branch' is used to detect the state when we are in process of Manifest branch change. When there is old Workspace config that does not have such item, it gets set to same value as 'manifest_branch'. Thus no forward breaking changes will be introduced.

### Simple example

Here is simple example how can it look like with almost all new features like Deep Manifest, Future Manifest and Manifest Marker at the same time:
![tsrc_status__almost_all_1](https://github.com/lomnido/tsrc/assets/135008914/ca777acd-64cb-4eb8-bebf-e701f481c0fd)

Here we can see 'repo-other-4' being a Deep Manifest leftover, but it also has Future Manifest description. While 'repo-other-5' is Future Manifest leftover, but no Deep Manifest description.

Note: Future Manifest leftovers cannot have Deep Manifest description as in such case it will become Deep Manifest leftovers with Future Manifest description.

Also you can see, that 'manifest' repository is on 'test' branch currently and also in Deep Manifest and in Future Manifest as well. Thus we may ignore red warning "(excepted: master)" as 'manifest' repository will going to change to 'test' branch anyway.

Future Manifest description with '( master << ::: )' means that previously there was no such repository, but after the `tsrc sync` (without any limiting options) there will be on the branch of 'master'.

One more thing to show here is that Deep Manifest block is always grouped together. This is not accident, this is intentional so that it still has a feel like real block. 
