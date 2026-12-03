# DevOps Conception Class
- Student: [Ek saroeun]

## Lesson 2: My CI/CD pipeline
- Project: RTRroom — Laravel API (rent, water, electricity invoices) + rtr_mobile Flutter app for owner/staff and tenants
- Trigger: Push to the `practice` branch on GitHub
- Target: Staging (Docker on my Mac, API through Caddy HTTPS on the building Wi-Fi) + Android test device/emulator

### Pipeline design
Code -> Test -> Build -> Release -> Deploy
1. Code: Write the API endpoint and the Flutter screen, then commit and push | Developer (me) | Commit on `practice` branch | Manual
2. Test: GitHub Actions runs `php artisan test` (Laravel) and `flutter analyze` + `flutter test` (Flutter) | GitHub Actions | Test results (green or red) | Auto
3. Build: Build the Docker image for the API and `flutter build apk --release` for the app | GitHub Actions | Docker image + APK file | Auto
4. Release: Check the test results, tag the version (`v1.0.0`) and write a short change note | Owner (me) | Git tag + release note + APK | Manual
5. Deploy: `git pull`, back up the database, `docker compose up -d --build`, `php artisan migrate`, install the APK on the test phone | Operations (me) | Running API on staging + app on test device | Manual

### Controls
On test/build failure: stop the pipeline, no release; fix the code on `practice` and push again | Release approval by: me (project owner), only when all checks are green
After deployment, check: API health (`/api` responds), login works, one invoice shows correct rent, water and electricity totals, backup log says OK | If it fails: roll back to the previous tag and restore the last database backup
Feedback for the next change: errors from `storage/logs/laravel.log`, test-phone results and tenant comments become a GitHub issue for the next change (example: "backup stopped after 29 Nov → add a failure warning")
Optional drawing: ![My pipeline](pipeline.png)