// [MOD:INIT] Thompson's Repair Clinic — Bootstrap, Admin Gate, Tabs, Save & Backup/Restore
(function () {
    const {
        ADMIN_PASSCODE,
        SESSION_UNLOCK_KEY,
        copyToClipboard,
        loadSavedState,
        sanitizeState,
        persistState
    } = window.TRC;

    // [MOD:INIT] 01. Shared Runtime Context & Admin Console DOM References
    const ctx = {
        state: loadSavedState(),
        activeQueueId: null,
        stageFilter: 'all',
        emailBodyManuallyEdited: false
    };
    if (ctx.state.queueItems.length > 0) {
        ctx.activeQueueId = ctx.state.queueItems[0].id;
    }

    const adminSection = document.getElementById('adminSection');
    const customerView = document.getElementById('customerView');
    const headerAdminBtn = document.getElementById('headerAdminBtn');
    const footerAdminBtn = document.getElementById('footerAdminBtn');
    const closeAdminSectionBtn = document.getElementById('closeAdminSectionBtn');
    const trcLockConsoleBtn = document.getElementById('trcLockConsoleBtn');
    const adminQuickLockBtn = document.getElementById('adminQuickLockBtn');
    const saveAllShopDataBtn = document.getElementById('saveAllShopDataBtn');
    const exportBackupJsonBtn = document.getElementById('exportBackupJsonBtn');
    const importBackupJsonBtn = document.getElementById('importBackupJsonBtn');
    const importBackupFileInput = document.getElementById('importBackupFileInput');

    const adminPasscodeGate = document.getElementById('adminPasscodeGate');
    const adminWorkspaceBody = document.getElementById('adminWorkspaceBody');
    const adminPasscodeInput = document.getElementById('adminPasscodeInput');
    const unlockAdminBtn = document.getElementById('unlockAdminBtn');
    const passcodeErrorMsg = document.getElementById('passcodeErrorMsg');
    const adminStatusBanner = document.getElementById('adminStatusBanner');

    const tabQueueBtn = document.getElementById('tabQueueBtn');
    const tabEstimateBtn = document.getElementById('tabEstimateBtn');
    const tabFinancialsBtn = document.getElementById('tabFinancialsBtn');
    const tabHistoryBtn = document.getElementById('tabHistoryBtn');
    const adminTabQueue = document.getElementById('adminTabQueue');
    const adminTabEstimate = document.getElementById('adminTabEstimate');
    const adminTabFinancials = document.getElementById('adminTabFinancials');
    const adminTabHistory = document.getElementById('adminTabHistory');

    // [MOD:INIT] 02. Status Banner, Console Lock & Tab Navigation
    function setAdminBanner(message, tone) {
        if (!adminStatusBanner) return;
        adminStatusBanner.textContent = message;
        if (tone === 'error') {
            adminStatusBanner.className = 'text-xs sm:text-sm font-semibold text-red-200 bg-red-950/90 border border-red-700 rounded-xl px-4 py-2.5';
        } else if (tone === 'success') {
            adminStatusBanner.className = 'text-xs sm:text-sm font-semibold text-emerald-200 bg-emerald-950/90 border border-emerald-700 rounded-xl px-4 py-2.5';
        } else {
            adminStatusBanner.className = 'text-xs sm:text-sm font-semibold text-slate-100 bg-steelPanel border border-slate-600 rounded-xl px-4 py-2.5';
        }
    }

    function isConsoleUnlocked() {
        try {
            return sessionStorage.getItem(SESSION_UNLOCK_KEY) === '1';
        } catch (e) {
            return false;
        }
    }

    function setConsoleUnlocked(unlocked) {
        try {
            if (unlocked) sessionStorage.setItem(SESSION_UNLOCK_KEY, '1');
            else sessionStorage.removeItem(SESSION_UNLOCK_KEY);
        } catch (e) {
            // Ignore storage restrictions
        }

        if (adminPasscodeGate) adminPasscodeGate.classList.toggle('hidden', unlocked);
        if (adminWorkspaceBody) adminWorkspaceBody.classList.toggle('hidden', !unlocked);
        if (trcLockConsoleBtn) trcLockConsoleBtn.classList.toggle('hidden', !unlocked);
        if (adminQuickLockBtn) adminQuickLockBtn.classList.toggle('hidden', !unlocked);
    }

    function switchAdminTab(tabName) {
        const isQueue = tabName === 'queue';
        const isEstimate = tabName === 'estimate';
        const isFinancials = tabName === 'financials';
        const isHistory = tabName === 'history';

        if (adminTabQueue) adminTabQueue.classList.toggle('hidden', !isQueue);
        if (adminTabEstimate) adminTabEstimate.classList.toggle('hidden', !isEstimate);
        if (adminTabFinancials) adminTabFinancials.classList.toggle('hidden', !isFinancials);
        if (adminTabHistory) adminTabHistory.classList.toggle('hidden', !isHistory);

        const setTabStyle = (btn, active) => {
            if (!btn) return;
            btn.className = active
                ? 'admin-tab-btn px-4 py-2 rounded-lg font-heading text-sm uppercase tracking-wide font-bold bg-flyerGold text-gunmetal cursor-pointer'
                : 'admin-tab-btn px-4 py-2 rounded-lg font-heading text-sm uppercase tracking-wide font-bold bg-gunmetal text-slate-200 hover:bg-brushedSteel cursor-pointer';
        };

        setTabStyle(tabQueueBtn, isQueue);
        setTabStyle(tabEstimateBtn, isEstimate);
        setTabStyle(tabFinancialsBtn, isFinancials);
        setTabStyle(tabHistoryBtn, isHistory);

        if (isEstimate && typeof ctx.renderEstimateTab === 'function') ctx.renderEstimateTab();
        if (isFinancials && typeof ctx.renderFinancials === 'function') ctx.renderFinancials();
        if (isHistory && typeof ctx.renderJobHistory === 'function') ctx.renderJobHistory();
    }

    // [MOD:INIT] 03. Register Feature Modules on ctx
    ctx.setAdminBanner = setAdminBanner;
    ctx.switchAdminTab = switchAdminTab;

    window.TRC.setupIntakeForm(ctx);
    window.TRC.setupBayAndHours(ctx);
    window.TRC.setupWorkflowRO(ctx);
    window.TRC.setupDviAndReplies(ctx);
    window.TRC.setupEstimateSheet(ctx);
    window.TRC.setupFinancialsLedger(ctx);

    // [MOD:INIT] 04. Save All Shop Data & JSON Backup/Restore
    function saveAllCurrentShopData(customMsg) {
        const active = typeof ctx.getActiveItem === 'function' ? ctx.getActiveItem() : null;
        const {
            easyMultInput,
            moderateMultInput,
            hardMultInput,
            paymentMethodSelect,
            paymentHandleInput,
            slotCalendarDateInput,
            slotCalendarTimeInput,
            appointmentSlotInput,
            bookingLinkInput,
            roConsumablesNoteInput
        } = ctx.domDvi || {};
        const {
            notifEmailToInput,
            web3formsKeyInput,
            pushWebhookUrlInput
        } = ctx.domBay || {};

        if (active) {
            if (slotCalendarDateInput) active.slotDate = slotCalendarDateInput.value;
            if (slotCalendarTimeInput) active.slotTime = slotCalendarTimeInput.value;
            if (appointmentSlotInput) active.slot = appointmentSlotInput.value;
            if (bookingLinkInput) active.bookingLink = bookingLinkInput.value;
            if (roConsumablesNoteInput) active.consumablesNote = roConsumablesNoteInput.value;
        }
        if (easyMultInput) ctx.state.easyMult = Math.max(0.1, parseFloat(easyMultInput.value) || 1.0);
        if (moderateMultInput) ctx.state.moderateMult = Math.max(0.1, parseFloat(moderateMultInput.value) || 1.25);
        if (hardMultInput) ctx.state.hardMult = Math.max(0.1, parseFloat(hardMultInput.value) || 1.5);
        if (paymentMethodSelect) ctx.state.paymentMethod = paymentMethodSelect.value;
        if (paymentHandleInput) ctx.state.paymentHandle = paymentHandleInput.value;
        if (notifEmailToInput) ctx.state.notificationEmail = notifEmailToInput.value.trim();
        if (web3formsKeyInput) ctx.state.web3formsKey = web3formsKeyInput.value.trim();
        if (pushWebhookUrlInput) ctx.state.pushWebhookUrl = pushWebhookUrlInput.value.trim();

        persistState(ctx.state);
        if (typeof ctx.renderQuoteQueue === 'function') ctx.renderQuoteQueue();
        if (typeof ctx.renderFinancials === 'function') ctx.renderFinancials();
        if (typeof ctx.renderJobHistory === 'function') ctx.renderJobHistory();
        if (typeof ctx.renderEstimateTab === 'function') ctx.renderEstimateTab();
        setAdminBanner(customMsg || '✓ Saved all Repair Orders, estimates, hours, financials, and job history.', 'success');
    }

    ctx.saveAllCurrentShopData = saveAllCurrentShopData;

    function openAdminSection(targetTab) {
        if (adminSection) adminSection.classList.remove('hidden');
        if (customerView) customerView.classList.add('hidden');

        if (isConsoleUnlocked()) {
            setConsoleUnlocked(true);
            switchAdminTab(targetTab || 'queue');
            setAdminBanner('Shop RO Board unlocked.', 'success');
        } else {
            setConsoleUnlocked(false);
            if (passcodeErrorMsg) passcodeErrorMsg.classList.add('hidden');
            if (adminPasscodeInput) {
                adminPasscodeInput.value = '';
                setTimeout(() => adminPasscodeInput.focus(), 50);
            }
            setAdminBanner('Shop RO Board opened. Enter shop passcode to unlock.', 'neutral');
        }
        if (adminSection) adminSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function returnToCustomerView() {
        if (adminSection) adminSection.classList.add('hidden');
        if (customerView) customerView.classList.remove('hidden');
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function lockAdminConsole() {
        setConsoleUnlocked(false);
        if (passcodeErrorMsg) passcodeErrorMsg.classList.add('hidden');
        if (adminPasscodeInput) adminPasscodeInput.value = '';
        setAdminBanner('Shop RO Board locked.', 'neutral');
    }

    function attemptUnlock() {
        const entered = adminPasscodeInput ? adminPasscodeInput.value.trim() : '';
        if (entered === ADMIN_PASSCODE) {
            if (passcodeErrorMsg) passcodeErrorMsg.classList.add('hidden');
            setConsoleUnlocked(true);
            switchAdminTab('queue');
            setAdminBanner('Unlocked Shop RO Board.', 'success');
        } else {
            if (passcodeErrorMsg) passcodeErrorMsg.classList.remove('hidden');
            setAdminBanner('Incorrect passcode.', 'error');
        }
    }

    // [MOD:INIT] 05. Wire Global Admin Buttons, Tabs & Startup State
    if (headerAdminBtn) headerAdminBtn.addEventListener('click', () => openAdminSection('queue'));
    if (footerAdminBtn) footerAdminBtn.addEventListener('click', () => openAdminSection('queue'));
    if (closeAdminSectionBtn) closeAdminSectionBtn.addEventListener('click', returnToCustomerView);
    if (trcLockConsoleBtn) trcLockConsoleBtn.addEventListener('click', lockAdminConsole);
    if (adminQuickLockBtn) adminQuickLockBtn.addEventListener('click', lockAdminConsole);

    if (saveAllShopDataBtn) {
        saveAllShopDataBtn.addEventListener('click', () => saveAllCurrentShopData());
    }

    if (exportBackupJsonBtn) {
        exportBackupJsonBtn.addEventListener('click', () => {
            saveAllCurrentShopData();
            const payload = {
                app: "Thompson's Repair Clinic",
                exportedAt: new Date().toISOString(),
                data: ctx.state
            };
            const jsonStr = JSON.stringify(payload, null, 2);
            copyToClipboard(jsonStr, () => {});

            const blob = new Blob([jsonStr], { type: 'application/json;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `thompsons-repair-clinic-backup-${new Date().toISOString().slice(0, 10)}.json`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            setAdminBanner('✓ Downloaded JSON backup file and copied JSON to clipboard.', 'success');
        });
    }

    if (importBackupJsonBtn && importBackupFileInput) {
        importBackupJsonBtn.addEventListener('click', () => {
            importBackupFileInput.value = '';
            importBackupFileInput.click();
        });

        importBackupFileInput.addEventListener('change', () => {
            const file = importBackupFileInput.files && importBackupFileInput.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    const parsed = JSON.parse(String(reader.result || '{}'));
                    const rawState = parsed && parsed.data && typeof parsed.data === 'object' ? parsed.data : parsed;
                    ctx.state = sanitizeState(rawState);
                    ctx.activeQueueId = ctx.state.queueItems.length ? ctx.state.queueItems[0].id : null;
                    ctx.stageFilter = 'all';
                    ctx.emailBodyManuallyEdited = false;
                    persistState(ctx.state);

                    ctx.syncHoursUI();
                    ctx.syncBayDisplay();
                    ctx.syncNotifInputsFromState();
                    ctx.syncRateAndPricingInputsFromState();
                    ctx.syncFinanceInputsFromState();
                    ctx.renderWorkflowStageFilterBar();
                    ctx.renderQuoteQueue();
                    ctx.loadItemIntoEditor(ctx.activeQueueId);
                    ctx.renderFinancials();
                    ctx.renderJobHistory();
                    ctx.renderEstimateTab();
                    setAdminBanner(`✓ Restored backup (${ctx.state.queueItems.length} open ROs, ${ctx.state.completedJobs.length} completed jobs).`, 'success');
                } catch (err) {
                    setAdminBanner('Could not read backup JSON file—check that it is a valid TRC backup.', 'error');
                }
            };
            reader.readAsText(file);
        });
    }

    if (tabQueueBtn) tabQueueBtn.addEventListener('click', () => switchAdminTab('queue'));
    if (tabEstimateBtn) tabEstimateBtn.addEventListener('click', () => switchAdminTab('estimate'));
    if (tabFinancialsBtn) tabFinancialsBtn.addEventListener('click', () => switchAdminTab('financials'));
    if (tabHistoryBtn) tabHistoryBtn.addEventListener('click', () => switchAdminTab('history'));

    if (unlockAdminBtn) unlockAdminBtn.addEventListener('click', attemptUnlock);
    if (adminPasscodeInput) {
        adminPasscodeInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') attemptUnlock();
        });
    }

    ctx.syncHoursUI();
    ctx.syncBayDisplay();
    ctx.syncNotifInputsFromState();
    ctx.syncRateAndPricingInputsFromState();
    ctx.syncFinanceInputsFromState();
    ctx.renderFlatRatePresetInfo();
    ctx.renderWorkflowStageFilterBar();
    ctx.renderQuoteQueue();
    ctx.loadItemIntoEditor(ctx.activeQueueId);
    ctx.renderFinancials();
    ctx.renderJobHistory();
    ctx.renderEstimateTab();
    setConsoleUnlocked(isConsoleUnlocked());
})();
