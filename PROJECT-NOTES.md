# Project notes: Eli & Barbara Hochstetler Family (family directory)

Read this first at the start of any new chat.

## Purpose
A private directory for the Eli & Barbara Hochstetler extended family. It is a copy of the Mahlon & Irene Miller Family site (GitHub `bilko97/family-directory`) with the same features, look and phone/iPad/desktop layouts, but completely separate data. See that repo's PROJECT-NOTES.md for the full feature list (tree, search, profiles, "How are we related?", birthdays, anniversaries, family map, story page, booklet printing, admin approvals).

**Keep it separate:** never change the Miller site, its `family_` tables, its `family-photos` storage bucket, or its repo from this project.

## How it differs from the Miller site
- Every name says Eli & Barbara Hochstetler: page title, header, welcome page, sign-in screen, story page, printouts (cover, back, Full pages) and the booklet PDF file name (`Hochstetler Family Directory - booklet.pdf`).
- The tree's home couple is **Eli Hochstetler** (first + last name match). If there is more than one Eli Hochstetler, the one married to a Barbara wins, then the oldest.
- Same Bible verse as the Miller site: Psalm 16:6 (may change later).
- Data lives in the `hfam_` tables and the private `hfam-photos` bucket.
- Browser storage keys start with `hd_` (Miller uses `fd_`).
- Wedding date: not known yet. When it's added (Spouse section on Eli's or Barbara's edit page), the welcome page shows it automatically.
- Story page: no chapters yet (only automatic "child is born" chapters). Welcome couple photo: not added yet (Eli's own photo shows until then). The upload button is not in the app; ask Claude to add the photo.

## Where things live
- GitHub repo: bilko97/hochstetler-directory (private)
- Netlify site URL: (not connected yet)
- Supabase project: `my-apps`, ID `noffhjrmfyucgojdczqx`, region us-east-1, URL https://noffhjrmfyucgojdczqx.supabase.co
- This Supabase project is shared by all of my apps, and the login accounts are shared too (one email/password works on every site). Each site still has its own approval list, so a Miller account can't see anything here until an admin here approves it.

## Files
- `index.html`: the whole app (plain JavaScript, no build step). Pinned libraries from jsDelivr: supabase-js 2.120.0, Leaflet 1.9.4, html2canvas 1.4.1, jsPDF 2.5.2.
- `config.js`: Supabase URL and the public *publishable* key. No secret keys, ever.

## Database (schema `public`, all with Row Level Security on)
Exact copies of the Miller tables, renamed from `family_` to `hfam_`:
- `hfam_users`, `hfam_people`, `hfam_parent_links`, `hfam_spouse_links`, `hfam_geocodes`, `hfam_story`
- Functions: `hfam_is_approved`, `hfam_is_admin`, `hfam_request_access` (the very first person to sign in becomes the approved admin), `hfam_admin_set_user`, `hfam_set_me`, `hfam_my_person`, `hfam_is_my_child`, `hfam_can_edit`, `hfam_can_edit_photo`, `hfam_can_claim_child`, `hfam_admin_set_person`, plus triggers that keep spouses' addresses matched and update timestamps.
- Storage bucket `hfam-photos` (private, 5 MB, jpeg/png/webp) with 4 rules: approved users view; whoever can edit that person uploads/changes/deletes.
- Shared, not copied: the Edge Function `geocode` (turns an address into a map spot; stores nothing). Map spots are remembered in `hfam_geocodes`.

## Settings changed by hand
- (to do) Supabase > Authentication > URL Configuration: add the new Netlify address to Redirect URLs. Do NOT change the Site URL (it belongs to the Miller site).

## Testing
Before each push, Claude loads the page in Chrome against a pretend family (no real database) at phone, phone-landscape, iPad and desktop sizes and checks: no Miller names, only `hfam_` tables and `hfam-photos` are used, the tree starts at Eli & Barbara, no sideways scrolling, no page errors.

## Change log
1. Created the site from the Miller app (`bilko97/family-directory` at commit 9315f31). Pointed it at the `hfam_` tables and `hfam-photos` bucket, changed every Miller name to Eli & Barbara Hochstetler, and made the tree start at Eli Hochstetler. No database change (the `hfam_` tables, functions, rules and bucket were already set up; checked that they match the Miller ones and are empty).
