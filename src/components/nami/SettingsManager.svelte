<script lang="ts">
  import { open } from '@tauri-apps/plugin-dialog';
  import {
    getOutputDir,
    getCookiesFile,
    getBrowserCookies,
    loadSettings,
    saveSettings,
  } from '$lib/stores/nami_settings_store.svelte';
  import { detectBrowsers, extractBrowserCookies, type DetectedBrowser } from '$lib/api/nami';
  import { showToast } from '$lib/stores/toast-store.svelte';
  import { onMount } from 'svelte';
  import { t } from '$lib/i18n';

  let outputDir = $state('');
  let cookiesFile = $state('');
  let browserCookies = $state('auto');
  let detectedBrowsers = $state<DetectedBrowser[]>([]);
  let saving = $state(false);
  let testingBridge = $state(false);

  let isDirty = $derived(
    outputDir.trim() !== getOutputDir().trim() ||
    cookiesFile.trim() !== getCookiesFile().trim() ||
    browserCookies.trim() !== getBrowserCookies().trim()
  );

  onMount(async () => {
    await loadSettings();
    outputDir = getOutputDir();
    cookiesFile = getCookiesFile();
    browserCookies = getBrowserCookies();

    try {
      detectedBrowsers = await detectBrowsers();
    } catch (err) {
      console.warn('Failed to detect browsers:', err);
    }
  });

  async function browseOutputDir() {
    try {
      const selected = await open({
        directory: true,
        multiple: false,
        title: $t('ui.NamiSettings.select_nami_output_directory'),
      });
      if (selected && typeof selected === 'string') {
        outputDir = selected;
      }
    } catch (err) {
      console.error('Failed to open directory dialog:', err);
    }
  }

  async function browseCookiesFile() {
    try {
      const selected = await open({
        directory: false,
        multiple: false,
        title: $t('ui.NamiSettings.select_netscape_cookies_file'),
        filters: [
          { name: $t('ui.NamiSettings.netscape_cookies_txt_cookies'), extensions: ['txt', 'cookies'] },
          { name: $t('ui.NamiSettings.all_files'), extensions: ['*'] },
        ],
      });
      if (selected && typeof selected === 'string') {
        cookiesFile = selected;
      }
    } catch (err) {
      console.error('Failed to open file dialog:', err);
    }
  }

  function clearCookies() {
    cookiesFile = '';
  }

  async function handleTestBridge() {
    testingBridge = true;
    try {
      const result = await extractBrowserCookies(browserCookies, 'instagram');
      showToast('success', result || $t('ui.NamiSettings.browser_bridge_connected_successfully'));
    } catch (err: unknown) {
      const msg = typeof err === 'string' ? err : err instanceof Error ? err.message : $t('ui.NamiSettings.bridge_test_failed');
      showToast('error', msg);
    } finally {
      testingBridge = false;
    }
  }

  async function handleSave() {
    saving = true;
    try {
      await saveSettings(outputDir, cookiesFile, browserCookies);
      outputDir = getOutputDir();
      cookiesFile = getCookiesFile();
      browserCookies = getBrowserCookies();
      showToast('success', $t('ui.NamiSettings.nami_settings_saved_successfully'));
    } catch (error) {
      console.error('Failed to save settings:', error);
      showToast('error', $t('ui.NamiSettings.failed_to_save_settings'));
    } finally {
      saving = false;
    }
  }
</script>

<div class="sm-page">
  <div class="section-header">
    <span class="section-header-title">{$t('ui.NamiSettings.storage_destination')}</span>
  </div>

  <div class="surface-card sm-group">
    <div class="sm-row">
      <div class="sm-label-col">
        <span class="sm-title">{$t('ui.NamiSettings.output_directory')}</span>
        <span class="sm-desc">{$t('ui.NamiSettings.destination_directory_for_all_saved_medi')}</span>
      </div>
      <div class="sm-action-col">
        <span class="sm-path-text" title={outputDir || $t('ui.NamiSettings.not_configured')}>
          {outputDir || $t('ui.NamiSettings.not_configured')}
        </span>
        <button type="button" class="btn btn-secondary" onclick={browseOutputDir}>
          {$t('ui.NamiSettings.browse')}
        </button>
      </div>
    </div>
  </div>

  <div class="section-header" style="margin-top: var(--space-4);">
    <span class="section-header-title">{$t('ui.NamiSettings.automatic_browser_cookie_bridge')}</span>
  </div>

  <div class="surface-card sm-group">
    <div class="sm-row">
      <div class="sm-label-col">
        <span class="sm-title">{$t('ui.NamiSettings.browser_session_bridge')}</span>
        <span class="sm-desc">{$t('ui.NamiSettings.automatically_reads_session_credentials_')}</span>
      </div>
      <div class="sm-action-col">
        <select bind:value={browserCookies} class="sm-select">
          <option value="auto">{$t('ui.NamiSettings.system_default_automatic')}</option>
          {#each detectedBrowsers as browser (browser.id)}
            <option value={browser.id}>
              {browser.name} {browser.is_default ? $t('ui.NamiSettings.default') : ''}
            </option>
          {/each}
          <option value="none">{$t('ui.NamiSettings.disabled_no_browser_cookies')}</option>
        </select>

        <button
          type="button"
          class="btn btn-secondary"
          onclick={handleTestBridge}
          disabled={testingBridge || browserCookies === 'none'}
          title={$t('ui.NamiSettings.verify_session_cookies_can_be_reached')}
        >
          {testingBridge ? $t('ui.NamiSettings.testing') : $t('ui.NamiSettings.test_bridge')}
        </button>
      </div>
    </div>

    <div class="sm-row">
      <div class="sm-label-col">
        <span class="sm-title">{$t('ui.NamiSettings.manual_cookie_jar_optional')}</span>
        <span class="sm-desc">{$t('ui.NamiSettings.use_a_netscape_cookies_txt_file_instead_')}</span>
      </div>
      <div class="sm-action-col">
        {#if cookiesFile}
          <span class="sm-path-text" title={cookiesFile}>{cookiesFile}</span>
          <button type="button" class="btn btn-ghost" onclick={clearCookies}>{$t('ui.NamiSettings.clear')}</button>
        {/if}
        <button type="button" class="btn btn-secondary" onclick={browseCookiesFile}>
          {cookiesFile ? $t('ui.NamiSettings.change') : $t('ui.NamiSettings.select_file')}
        </button>
      </div>
    </div>
  </div>

  <!-- Save Button -->
  <div class="sm-save-row">
    <button
      type="button"
      class="btn btn-lg btn-primary"
      onclick={handleSave}
      disabled={saving || !isDirty}
    >
      {saving ? $t('ui.NamiSettings.saving') : $t('ui.NamiSettings.save_settings')}
    </button>
  </div>
</div>

<style>
  .sm-page {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    width: 100%;
  }

  .sm-group {
    display: flex;
    flex-direction: column;
  }

  .sm-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-4);
    padding: var(--space-4);
    border-bottom: var(--hairline) solid var(--separator);
  }

  .sm-row:last-child {
    border-bottom: none;
  }

  .sm-label-col {
    display: flex;
    flex-direction: column;
    gap: 3px;
    flex: 1;
    min-width: 0;
  }

  .sm-title {
    font-size: var(--text-base);
    font-weight: 500;
    color: var(--text);
  }

  .sm-desc {
    font-size: var(--text-sm);
    color: var(--text-dim);
    line-height: 1.4;
  }

  .sm-action-col {
    display: flex;
    align-items: center;
    gap: var(--space-2);
    flex-shrink: 0;
  }

  .sm-path-text {
    max-width: 200px;
    font-size: var(--text-sm);
    color: var(--text-muted);
    font-family: var(--font-mono);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .sm-select {
    min-width: 190px;
  }

  .sm-save-row {
    display: flex;
    justify-content: flex-end;
    margin-top: var(--space-4);
  }
</style>
