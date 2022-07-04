**Before following the steps below, please ensure that ["Setting up user permissions and privileges in the new CantusDB"](https://github.com/DDMAL/CantusDB/wiki/Setting-up-user-permissions-and-privileges-in-the-new-CantusDB) has been completed already.**

1. Delete all, if any, users in the Django admin interface.
2. Run `python old_users_list.py`. Using `oldcantususer_uid_role.csv`, which has a list of all users' ids, this script will scrape user data from the old CantusDB's user detail page into a new csv.
3. Run `python manage.py add_all_users`. Using the newly created csv, this command will add all users according to the user data specified in the csv.
4. Run `python manage.py createsuperuser` to create an admin account.