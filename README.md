# Clarity Dental Clinic — doctor pages

One page per doctor at `/<slug>` (e.g. `/dr-amr-elkammah`), and a list of all doctors at `/`.

Data comes live from the Google Sheet "Clarity Doctors" (tab `Doctors`). The sheet must be shared as **Anyone with the link: Viewer**. If the sheet can't be read, the page falls back to `doctors.json`.

Doctor photos: put a link in the `photo` column, or add `photos/<slug>.jpg` to this repo.
