By now, most everyone has heard or been told, use a password manager, use separate passwords for each site, and most importantly use strong passwords.  Additionally use 2-factor or MFA (Multi-factor) authentication everywhere you can.

All of these are excellent advice.  They are all important and NOT independent of each other.

1. Use a password manager
  Some are better than others, and will fit the need for each person differently.  A person who only has a computer and that's it, doesn't necessarily need a password manager that automatically syncs to multiple devices.  That same fact won't be true for another.  But choose a password manager, and use it.  DON"T WRITE DOWN PASSWORDS!

2. Use separate passwords for each site.  This is much harder said than done, though a password manager can help.  I personally struggle with this myself.  But this is absolutely true.  By using a separate password for each site/account, if one account get accessed by someone unauthorized, having a different password everywhere else will at the very least make getting to other accounts take longer.  At the very least try to have different passwords for each type of site, social media versus banking, versus shopping, etc.

3. Use strong passwords.  STOP using password as your password, and stop using short and relatively simple passwords.  This is probably the most important.  Make your password longer and easy to remember (use a phrase instead of a single word).  A 12 character password can be figured in a matter of hours to days.  A 16 character password will take months or longer assuming it is never changed.

4. Use 2-factor/multi-factor authentication
  Many sites and services (though not all) offer an option for 2FA/MFA.  This will have you use an app like Google Authenticator, or Microsoft Authenticator or something similar, and when you login, will prompt you for a code (usually numeric) that changes every 30-60 seconds.  This makes accessing an account much more difficult for things not authorized.

Perhaps you have heard of 'haveibeenpwned', a website of curated breach data provided by a security expert.  If you plug in your email address, while it won't tell you which password, or necessarily which site, it will tell you if that email address was included in any breach data.  If so, the account(s) associated with that email, may also have a compromised password.  Change that accounts password immediately.  Don't question whether you should or not, whether its necessary or not.  Assuming you aren't royalty or head of state, or other high profile figure, hackers/bad actors are not likely targeting you specifically, but anything belonging to you that they can gain access to for other nefarious use or activity.  All hacks have 3 main goals, money, disruption of service, or stealing of data.  They either want money from their target, or want to disrupt a service (sometimes for money), or want the data associated with a service, or any combination of these things.

While you aren't likely to be a direct target, poor security in the form of any password for anything you have a password for can be used against you or someone else to further the act.

In my case, I use the 'haveibeenpwned' API in my smarthome, and monitor a short list of email addresses.  If when any of these trigger an increase in the count of breaches where it was included, then action is taken immediately.  Tools such as Node-Red have a built in function that will check the configured passwords against that service to make sure those passwords are "safe" to use.  Should a tool indicate that password has been exposed, that password is no longer safe to use ever again.  Change it immediately.


