# code-index (يُولَّد تلقائياً — لا تقرأه كاملاً)

> الاستعمال: `Grep "اسم_الرمز" docs/code-index.md` ثم Read بنطاق أسطر من الملف الناتج.

<!-- repomap:auto:start (tools/repomap.py — لا تعدّل يدوياً) -->
## Code index (auto)
> 130 ملفاً · 33800 سطراً. للتفاصيل: Grep باسم الرمز ثم Read بنطاق أسطر، لا تقرأ الملفات الكبيرة كاملة.
> الأكبر: package-lock.json 2659 · StorySetupForm.tsx 2455 · server.ts 2065 · StoryReader.tsx 1310 · SelfTest.tsx 1237 · gemini.ts 1090 · video.ts 1054 · dailyIdeas.ts 744

### ./
- CHANGELOG.md (52)
- README.en.md (129)
- README.md (160)
- index.html (29)
- metadata.json (8)
- package-lock.json (2659)
- package.json (40)
- server.ts (2065): getEnvApiKey, makeSession, getSession, getCandidateSessions, getAiClient, classify, isZeroQuota +32
- tsconfig.json (25)
- vite.config.ts (73): versionManifestPlugin
### .github/workflows/
- repomap.yml (41)
- unpack-zip.yml (79)
### cloudflare/video-queue/
- README.md (43)
- test-queue.mjs (62): ok, call, j, j2
- worker.js (199): json, fail, safeEqual, roleOf, ensure, touchWorker, view
### colab/
- README.md (9)
- sawan_worker.py (181): Queue, frames_for, crop_ratio, make_generator, run_forever, main
- test_worker.py (73): check, call, enqueue, generate
### public/
- sw.js (62)
- version.json (6)
### scripts/
- build-colab-notebook.py (78): md, code
- check-version.mjs (59)
### shared/
- config.ts (88): buildSharedSystemInstruction
- promptRules.ts (316): artDirectionLine, stripBrandNames, findPreset, normalizeStyleConsistencyId, getStyleLock, resolveStyleConsistencyKeywords, resolveAudience +4
- videoRules.ts (41): clipSecondsFor, videoAspectFor, partsForText, estimateCostUsd, clipId
### src/
- App.tsx (298): getInitialLanguage, SectionFallback, App
- config.ts (119): getStudioSettings, saveStudioSettings, getEffectiveWatermarkText
- constants.ts (341): getCoverTitleClasses
- index.css (358)
- main.tsx (47)
- types.ts (283)
- version.ts (139): isBumpType, incrementVersion, compareVersions
- vite-env.d.ts (5)
### src/components/
- SelfTest.tsx (1237): page, fixture, eq, verStr, SelfTest
### src/components/apiKey/
- ApiKeyGate.tsx (208): ApiKeyGate
- FreeEngineCard.tsx (139): WebFreeToggle, FreeEngineCard
- PreflightBanner.tsx (61): PreflightBanner
### src/components/common/
- AppHealthModal.tsx (564): AppHealthModal
- BrandIcons.tsx (220): LanternSvg, DialectBadgeSvg, TemplateIconSvg, MagnetSvg, MagnetObjectSvg, VolcanoSvg, CandySvg
- ErrorBoundary.tsx (324): ErrorBoundary
- ErrorDetails.tsx (143): ErrorDetails
- LuxurySelect.tsx (272): LuxurySelect
- MiniQuiz.tsx (131): MiniQuiz
- OnboardingModal.tsx (198): hasSeenOnboarding, markOnboardingSeen, OnboardingModal
- StyleThumb.tsx (206): StyleThumb
### src/components/games/
- CandyGame.tsx (214): a, CandyGame
- CatchGame.tsx (194): readBest, CatchGame
- ChemGame.tsx (67): makeQuestion, ChemGame
- FaultGame.tsx (105): FaultGame
- GamesDashboard.tsx (154): GamesDashboard
- GeneratorMotorGame.tsx (139): isExact, DeviceCard, GeneratorMotorGame
- MagnetGame.tsx (102): MagnetGame
- MriGame.tsx (88): MriGame
- QuizMasterGame.tsx (163): QuizMasterGame
- TransformerGame.tsx (96): randomTurns, makeTurns, Coil, TransformerGame
- VolcanoGame.tsx (61): VolcanoGame
- elements.ts (19)
- gameKit.tsx (62): GameShell, ResultBanner
### src/components/layout/
- Credits.tsx (125): hrefFor, Credits
- NavBar.tsx (206): NavBar
### src/components/library/
- Library.tsx (144): Library
### src/components/nameMeaning/
- NameMeaning.tsx (93): NameMeaning
### src/components/readLearn/
- LearnActions.tsx (100): LearnActions
- ReadLearn.tsx (266): readAge, normalize, ReadLearn
### src/components/story/
- AiClipsPanel.tsx (265): readSource, AiClipsPanel
- Book3DViewer.tsx (629): Book3DViewer
- BookTemplateBrowser.tsx (147): BookTemplateBrowser
- ColabSetup.tsx (118): ColabSetup
- FamilyRecorder.tsx (163): FamilyRecorder
- FullPageEditor.tsx (238): FullPageEditor
- GenerationProgress.tsx (89): GenerationProgress
- HeroPicker.tsx (204): HeroPicker
- ImageMagnifierModal.tsx (335): ImageMagnifierModal
- InteractiveBookReader.tsx (379): InteractiveBookReader
- InteractiveBranches.tsx (99): InteractiveBranches
- InteractiveFlipbook.tsx (265): InteractiveFlipbook
- LivingCanvas.tsx (178): LivingCanvas
- PageTools.tsx (155): copyText, PageTools
- PrintPreviewModal.tsx (668): measureImageBlob, PrintPreviewModal
- PrintableStory.tsx (215): PrintableStory
- QuizCard.tsx (109): QuizCard
- ShareMenu.tsx (58): ShareMenu
- SleepMode.tsx (180): SleepMode
- StoryGallery.tsx (424): StoryGallery
- StoryReader.tsx (1310): StoryReader
- StorySetupForm.tsx (2455): loadPersistedWizardState, savePersistedWizardState, readPreset, countWords, StorySetupForm
- VideoExportSheet.tsx (257): VideoExportSheet
- VoiceClonerModal.tsx (486): VoiceClonerModal
- VoiceDictationModal.tsx (427): VoiceDictationModal
### src/data/
- bookTemplates.ts (360)
- dailyIdeas.ts (744): getTodayDateKey, hashSeed, pickDailyIdea, isDailyIdeaDismissedToday, dismissDailyIdeaForToday
- learnCards.ts (187): firstSentence
- storyTypes.ts (342)
### src/hooks/
- useContinueStory.ts (88): useContinueStory
- useIllustrator.ts (414): shouldPauseAtPreviewGate, useIllustrator
- useNarration.ts (163): useNarration
- useTheme.ts (27): getInitialTheme, useTheme
### src/services/
- ambientAudio.ts (297): detectAmbientEnvironment, AmbientEngine
- animation.ts (60): clip, animationPrompt, allAnimationPrompts, animationPackText
- api.ts (327): isArabicUi, scheduleApiNotify, scheduleErrorNotify, getErrorLog, subscribeErrorLog, getApiRequestHistory, subscribeApiHistory +11
- apiKey.ts (255): normalize, readSession, getApiKey, getUserApiKey, setSharedServerSession, openVault, vaultSet +18
- appHealth.ts (313): redactSecretsFromText, containsRawSecretPattern, buildSafeHealthReportJson, formatBytesAr, extractErrorEngineAndModel, collectIndexedDbStats, getStorageEstimateSafe +2
- audioLevel.ts (78): findData, wavRms, normalizeWav, normalizeWavBlob
- colabQueue.ts (182): normalizeQueueUrl, loadColabConfig, saveColabConfig, clearColabConfig, isWorkerOnline, sleep, call +8
- db.ts (218): newId, upgradeDbSchema, openDb, dbDelete, hashText, saveAlbumCharacter, listAlbumCharacters +4
- draftManager.ts (47): saveStoryDraft, getStoryDraft, clearStoryDraft
- export.ts (134): safeFileName, extFor, exportStoryAsPDF, exportPrintBook, exportImagesAsZip, saveStoryAsJSON, loadStoryFromJSON
- feedback.ts (51): prefersReducedMotion, playTone, feedback
- gemini.ts (1090): buildQualityAssuranceModifiers, isAdultCharacter, classifyStoryPrompt, isAdultStory, getArtStylePrompt, wordsOf, countWords +46
- imageEngine.ts (441): recordDrawnImage, getDrawnImagesLog, subscribeDrawnImages, SkippedImage, orderModelsByQuality, injectedKey, isZeroQuota +20
- imageQA.ts (26): checkIllustration
- learn.ts (76): toQuiz, askAnything, quizFor, topicQuiz, illustrate, speak
- library.ts (238): isRuntimeUrl, toRecord, migrateImage, hydrateStory, saveStory, listStories, loadStory +8
- media.ts (354): sniffMime, toSrc, base64ToBlob, blobToBase64, srcToBlob, loadBitmap, reencode +14
- mobileAudio.ts (64): unlockAudio, initMobileAudioUnlock, safePlayAudio
- multiVoice.ts (62): parseDramatizedText
- narration.ts (154): getVoice, setVoice, isArabicStory, cached, audioId, familyId, FamilyVoiceMissing +9
- pdf.ts (194): esc, waitForImages, generatePDFBlob
- printBook.ts (503): computePrintPageDimensionsMm, computePrintPageMarginsMm, computeImageEffectiveDpi, loadFullResBlobForPrint, lowMemory, loadBitmapFromSource, coverFit +3
- progress.ts (110): todayKey, read, commit, getProgress, subscribe, useProgress, starsFor +9
- storageManager.ts (49): getStorageReport, cleanImageCache
- storyBundle.ts (166): isAr, extFor, pad, storyPlainText, shareMessage, appLink, canNativeShare +5
- versionCheck.ts (60): checkSilentUpdate
- video.ts (1054): waitEvent, loadClipPlayer, seekClip, disposeClipPlayer, ease, easeInOut, fitBase +14
- videoClips.ts (216): storyKey, listClips, deleteClipsOf, deleteClip, clipsByPage, planClips, buildClipPrompt +5
- videoFormats.ts (55): even, getFormat, getQuality, videoSize, bitrateFor, maxQuality
- voiceClone.ts (139): analyzeVoiceAudio, saveClonedVoiceProfile, subscribeClonedVoice, notifyClonedVoiceChange, getClonedVoiceProfile, hasClonedVoiceProfile, deleteClonedVoiceProfile +1
- watermark.ts (170): computeRegionLuminance, ensureWatermarkFontLoaded, drawHollowWatermarkOnCanvas, applyHollowWatermarkToBlob, applyHollowWatermarkToDataUrl
### src/shared/
- modelRules.ts (25)
### tools/
- repomap.py (146): files, symbols, build, main
<!-- repomap:auto:end -->
