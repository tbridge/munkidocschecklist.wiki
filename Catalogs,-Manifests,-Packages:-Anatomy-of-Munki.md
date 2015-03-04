Munki consists of four major object types that you're going to need to be familiar with. Each of them have clear roles and structures, and it's really important to understand how they all fit together and how to build them.

####Manifests

Much like a shipping manifest, Munki's Manifests are a list of items that must be checked off during a run of the Managed Software Center tools. Manifests are structured XML files that conform to the Apple PLIST DTD. They contain a number of key arrays designed to denote specific procedures.

######Catalogs

Manifests require Catalogs to properly reference packages. Think of Catalogs like a retail store, and think of Manifests like a shopping list. All the items on a manifest need to be present in the Catalog for a successful run. This would also allow you to have different versions of a software package for a production catalog than for testing catalogs. 

#####Managed Installs

This is the shopping list of packages from the repository that Munki will install on a machine that references this manifest. 

#####Managed Uninstalls

This is the shopping list of packages from the repository that Munki will uninstall on a machine that references this manifest.

#####Included Manifests

A manifest may include another manifest's name for reference. This would allow you to have multiple manifests for a given machine. For example, you might have a master apps manifest, a creative apps manifest, and a windows vm manifest that installs three separate sets of packages. Your machine's manifest could reference them all for simplicity's sake, and for the sake of only having to update a few manifests, rather than every manifest, when changes and updates are made.

#####Managed Updates

If you have update packages for installed packages on a machine, they can go in the Managed Updates section.

#####Optional Installs

If you have software that Users may install themselves, but aren't required to have, they can go here, and then they are available from within Managed Software Center for optional download and install.