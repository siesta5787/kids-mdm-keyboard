# Kids MDM Keyboard

A plain, offline on-screen keyboard for a child's Android phone, part of the Kids MDM stack
(pairs with [kids-launcher-mdm](https://github.com/siesta5787/kids-launcher-mdm) and
[kid-phone-server](https://github.com/siesta5787/kid-phone-server)). Package
`com.kidsmdm.keyboard`.

It's built on [Fossify Keyboard](https://github.com/FossifyOrg/Keyboard) (copied, not forked;
see `CLAUDE.md` for the exact upstream commit) with everything outside the keyboard itself
removed:

- No app icon, main screen, settings, about, customization or clipboard-manager screens. The
  only component is the input method service.
- No long-press menu on the comma key (emoji + settings), no language picker on space-bar long
  press, no settings link from Android's keyboard settings.
- Sliding on the space bar doesn't move the cursor.
- The settings gear in the top bar is an emoji button instead.
- Fixed settings (Fossify's defaults except: emoji key next to the space bar off, popup on
  keypress off, vibrate on keypress off).
- No internet permission (as upstream), no storage permission, backups off.

## License

GPL-3.0, as upstream. See `LICENSE`.
