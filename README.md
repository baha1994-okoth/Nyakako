PUT NYAKOKO ONLINE

1. Database (supabase.com): create a free account and a new project.
2. Open setup.sql, replace CHANGE-ME-NOW with your Admin password, paste it all into SQL Editor and press Run.
3. In Project Settings, copy the Project URL and the publishable (or anon) key into site/config.js.
   Never use the secret / service_role key.
4. Website (github.com): create a public repository named nyakoko, upload the files INSIDE the "site" folder, then Settings > Pages > Deploy from a branch > main / (root).
   Never upload setup.sql or backup files.
5. Open the link, sign in as Admin with the password from step 2.
6. Old records: Reports & backup > Restore backup, using the backup file from your computer version.
7. Members > Edit: give each person a PIN or password (at least 6 characters). They sign in with their phone number.
   A person registered as Secretary has the same powers as Admin.

GOOD TO KNOW
- Only Secretary/Admin can change records; the database enforces this.
- Every earlier copy of the records is kept in the "history" table (Supabase > Table Editor).
- 5 wrong passwords lock that account for 15 minutes.
- The free plan pauses a project after about a week of low activity. Resume it from the Supabase dashboard.
- Keep backup files and setup.sql private.
