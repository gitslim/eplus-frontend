<script context="module">
    import SvelteSeo from 'svelte-seo'
</script>

<script>
    import { t } from 'svelte-i18n'
    import { session } from '$app/stores'
    import Icon from 'fa-svelte'
    import { faPhone } from '@fortawesome/free-solid-svg-icons'
    import HiddenH1 from '$lib/components/HiddenH1.svelte'
    import Modal from '$lib/components/Modal.svelte'
    import ContactForm from '$lib/components/ContactForm.svelte'
    import CogenerationScheme from '$lib/components/CogenerationScheme.svelte'

    $: currentLocale = $session?.locale || 'ru'

    // Active brand filter for GPU Price List ('all' | 'weichai' | 'mwm')
    let brandFilter = 'all'

    // Optional selected row power (kW) for quick commercial proposal request
    let selectedPower = null

    // Modal state per trigger
    let heroSubmitted = false
    let priceSubmitted = false
    let bottomSubmitted = false

    // Exact price list data from Прайс.xlsx (values in million RUB, displayed to 2 decimals per Excel format "0.00")
    const gpuPriceRows = [
        { power: 300,  wSupply: 14.38,  wProject: 0.80,  wMount: 0.54,  mSupply: 17.55,  mProject: 0.88,  mMount: 0.38 },
        { power: 500,  wSupply: 23.96,  wProject: 1.20,  wMount: 0.90,  mSupply: 29.25,  mProject: 1.46,  mMount: 0.63 },
        { power: 1000, wSupply: 47.93,  wProject: 2.40,  wMount: 1.80,  mSupply: 58.50,  mProject: 2.93,  mMount: 1.25 },
        { power: 1500, wSupply: 71.89,  wProject: 3.59,  wMount: 2.70,  mSupply: 87.75,  mProject: 4.39,  mMount: 1.88 },
        { power: 2000, wSupply: 95.85,  wProject: 4.79,  wMount: 3.60,  mSupply: 117.00, mProject: 5.85,  mMount: 2.50 },
        { power: 3000, wSupply: 143.78, wProject: 7.19,  wMount: 5.40,  mSupply: 175.50, mProject: 8.78,  mMount: 3.75 },
        { power: 4000, wSupply: 191.71, wProject: 9.59,  wMount: 7.20,  mSupply: 234.00, mProject: 11.70, mMount: 5.00 },
        { power: 5000, wSupply: 239.64, wProject: 11.98, wMount: 9.00,  mSupply: 292.50, mProject: 14.63, mMount: 6.25 },
        { power: 6000, wSupply: 287.56, wProject: 14.38, wMount: 10.80, mSupply: 351.00, mProject: 17.55, mMount: 7.50 },
        { power: 7000, wSupply: 335.49, wProject: 16.77, wMount: 12.60, mSupply: 409.50, mProject: 20.48, mMount: 8.75 },
        { power: 8000, wSupply: 383.42, wProject: 19.17, wMount: 14.40, mSupply: 468.00, mProject: 23.40, mMount: 10.00 }
    ]

    function formatPower(num, loc) {
        return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, loc === 'en' ? ',' : '\u00A0')
    }

    function formatPrice(num, loc) {
        const fixed = num.toFixed(2)
        return loc === 'en' ? fixed : fixed.replace('.', ',')
    }

    function toggleRow(power) {
        selectedPower = selectedPower === power ? null : power
    }

    function reachGoal() {
        if (typeof window !== 'undefined' && typeof window.ym === 'function') {
            window.ym(54841009, 'reachGoal', 'lidformsiteyagtm')
        }
    }

    $: reasons = [1, 2, 3, 4, 5].map((n) => ({
        num: `0${n}`,
        title: $t(`power_centers_page.reason_${n}_title`),
        text: $t(`power_centers_page.reason_${n}_text`)
    }))

    $: selectionRows = [1, 2, 3, 4, 5, 6, 7].map((n) => ({
        task: $t(`power_centers_page.sel_${n}_task`),
        type: $t(`power_centers_page.sel_${n}_type`),
        output: $t(`power_centers_page.sel_${n}_output`),
        relevance: $t(`power_centers_page.sel_${n}_relevance`),
        objects: $t(`power_centers_page.sel_${n}_objects`)
    }))

    $: designItems = [1, 2, 3, 4, 5, 6, 7, 8].map((n) => $t(`power_centers_page.design_item_${n}`))

    $: algoSteps = Array.from({ length: 12 }, (_, idx) => {
        const n = idx + 1
        return {
            num: n < 10 ? `0${n}` : `${n}`,
            title: $t(`power_centers_page.algo_${n}`)
        }
    })

    $: priceLead = {
        title: selectedPower
            ? `Запрос КП на ГПУ ${formatPower(selectedPower, 'ru')} кВт`
            : 'Запрос КП со страницы Энергоцентры (Прайс-лист на ГПУ)',
        comments: selectedPower
            ? `Интересует ГПУ мощностью ${formatPower(selectedPower, 'ru')} кВт (${brandFilter === 'all' ? 'Weichai / MWM' : brandFilter.toUpperCase()})`
            : `Страница: Проектирование энергоцентров (${brandFilter === 'all' ? 'Weichai / MWM' : brandFilter.toUpperCase()})`
    }

    $: showWeichai = brandFilter === 'all' || brandFilter === 'weichai'
    $: showMwm = brandFilter === 'all' || brandFilter === 'mwm'
</script>

<SvelteSeo
    title="{$t('power_centers_page.meta_title')}"
    description="{$t('power_centers_page.meta_description')}"
/>

<svelte:head>
    <meta property="og:type" content="article" />
    <meta property="og:title" content="{$t('power_centers_page.meta_title')}" />
    <meta property="og:description" content="{$t('power_centers_page.meta_description')}" />
    <meta property="og:url" content="https://xn--c1adkmgpem4hrai.xn--p1ai/page/proektirovanie-energocentrov" />
    <meta property="og:image" content="https://xn--c1adkmgpem4hrai.xn--p1ai/images/energocentri/hero-bg.jpg" />
</svelte:head>

<HiddenH1>{$t('power_centers_page.meta_h1')}</HiddenH1>

<main class="ep-page">
    <!-- 1. HERO SECTION -->
    <section class="hero is-medium ep-hero">
        <div class="ep-hero__overlay"></div>
        <div class="hero-body ep-hero__body">
            <div class="columns">
                <div class="column is-7-desktop is-10-tablet ep-hero__content">
                    <h2 class="title titlefor has-text-white has-text-weight-normal ep-hero__title">
                        {$t('power_centers_page.hero_title')}
                    </h2>
                    <p class="ep-hero__subtitle">{$t('power_centers_page.hero_subtitle')}</p>
                    <p class="ep-hero__desc">{$t('power_centers_page.hero_desc')}</p>
                    <p class="ep-hero__badge">{$t('power_centers_page.hero_badge')}</p>
                    <div class="ep-hero__actions">
                        <Modal>
                            <div slot="trigger" let:open>
                                <button
                                    type="button"
                                    class="button is-primary is-large is-raunded ep-cta-btn"
                                    on:click={() => { heroSubmitted = false; open(); }}
                                >
                                    {$t('power_centers_page.hero_cta')}
                                </button>
                            </div>
                            <div slot="content" class="modal-content" let:store={{ close }}>
                                <div class="box">
                                    {#if heroSubmitted}
                                        <div class="notification is-light is-success">
                                            <button type="button" class="delete" on:click={close}></button>
                                            {$t('form.request_accepted')}
                                        </div>
                                    {:else}
                                        <h3 class="title is-4 mb-4">{$t('power_centers_page.modal_title_calc')}</h3>
                                        <ContactForm
                                            lead={{ title: 'Энергоцентры: Рассчитать стоимость', comments: 'Заявка с первого экрана страницы Проектирование энергоцентров' }}
                                            on:success={() => { reachGoal(); heroSubmitted = true; }}
                                        />
                                    {/if}
                                </div>
                            </div>
                        </Modal>
                    </div>
                    <div class="subtitle ep-hero__phone">
                        <a
                            rel="external"
                            class="has-text-white zphone"
                            href="tel:+74957907697"
                        >
                            <Icon icon={faPhone} />
                            <span class="callibri_phone zphone">+7 (495) 790-76-97</span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 2. TREND CALLOUT -->
    <section class="ep-section ep-section--white ep-section--tight">
        <div class="ep-fluid">
            <div class="ep-callout">
                <p class="ep-callout__title">{$t('power_centers_page.trend_title')}</p>
                <p class="ep-callout__text">{$t('power_centers_page.trend_text')}</p>
            </div>
        </div>
    </section>

    <!-- 3. 5 REASONS -->
    <section class="ep-section ep-section--gray">
        <div class="ep-fluid">
            <h2 class="title titlefor ep-heading">{$t('power_centers_page.reasons_title')}</h2>
            <div class="ep-reasons-grid">
                {#each reasons as item}
                    <article class="box ep-reason-card">
                        <div class="ep-reason-card__num">{item.num}</div>
                        <h3 class="ep-reason-card__title">{item.title}</h3>
                        <p class="ep-reason-card__text">{item.text}</p>
                    </article>
                {/each}
            </div>
        </div>
    </section>

    <!-- 4. POWER CENTER SELECTION TABLE -->
    <section class="ep-section ep-section--white">
        <div class="ep-fluid">
            <h2 id="selection-table-heading" class="title titlefor ep-heading">
                {$t('power_centers_page.selection_title')}
            </h2>

            <div
                tabindex="0"
                role="region"
                aria-labelledby="selection-table-heading"
                class="ep-table-wrapper ep-table-wrapper--selection"
            >
                <table class="ep-selection-table">
                    <thead>
                        <tr>
                            <th scope="col">{$t('power_centers_page.selection_col_task')}</th>
                            <th scope="col">{$t('power_centers_page.selection_col_type')}</th>
                            <th scope="col">{$t('power_centers_page.selection_col_output')}</th>
                            <th scope="col">{$t('power_centers_page.selection_col_relevance')}</th>
                            <th scope="col">{$t('power_centers_page.selection_col_objects')}</th>
                        </tr>
                    </thead>
                    <tbody>
                        {#each selectionRows as row}
                            <tr>
                                <th scope="row" class="ep-selection-table__task">{row.task}</th>
                                <td data-label="{$t('power_centers_page.selection_col_type')}">{row.type}</td>
                                <td data-label="{$t('power_centers_page.selection_col_output')}">{row.output}</td>
                                <td data-label="{$t('power_centers_page.selection_col_relevance')}">{row.relevance}</td>
                                <td data-label="{$t('power_centers_page.selection_col_objects')}">{row.objects}</td>
                            </tr>
                        {/each}
                    </tbody>
                </table>
            </div>

            <p class="ep-footnote">{$t('power_centers_page.selection_note')}</p>
        </div>
    </section>

    <!-- 5. GPU PRICE LIST -->
    <section id="price-list" class="ep-section ep-section--gray">
        <div class="ep-fluid">
            <div class="ep-price-header">
                <div class="ep-price-header__text">
                    <h2 id="gpu-price-heading" class="title titlefor ep-heading ep-heading--compact">
                        {$t('power_centers_page.price_title')}
                    </h2>
                    <p class="ep-lead">{$t('power_centers_page.price_subtitle')}</p>
                </div>

                <div class="ep-brand-tabs" role="group" aria-label="{$t('power_centers_page.price_title')}">
                    <button
                        type="button"
                        class="ep-brand-tab"
                        class:is-active={brandFilter === 'all'}
                        aria-pressed={brandFilter === 'all'}
                        on:click={() => (brandFilter = 'all')}
                    >
                        {$t('power_centers_page.price_filter_all')}
                    </button>
                    <button
                        type="button"
                        class="ep-brand-tab ep-brand-tab--weichai"
                        class:is-active={brandFilter === 'weichai'}
                        aria-pressed={brandFilter === 'weichai'}
                        on:click={() => (brandFilter = 'weichai')}
                    >
                        {$t('power_centers_page.price_filter_weichai')}
                    </button>
                    <button
                        type="button"
                        class="ep-brand-tab ep-brand-tab--mwm"
                        class:is-active={brandFilter === 'mwm'}
                        aria-pressed={brandFilter === 'mwm'}
                        on:click={() => (brandFilter = 'mwm')}
                    >
                        {$t('power_centers_page.price_filter_mwm')}
                    </button>
                </div>
            </div>

            <div class="ep-price-card">
                <div
                    tabindex="0"
                    role="region"
                    aria-labelledby="gpu-price-heading"
                    class="ep-table-wrapper ep-table-wrapper--price"
                >
                    <table class="ep-price-table" class:is-single-brand={brandFilter !== 'all'}>
                        <thead>
                            <tr class="ep-price-table__group-row">
                                <th scope="col" rowspan="2" class="ep-price-table__power-head">
                                    {$t('power_centers_page.price_col_power')}
                                </th>
                                {#if showWeichai}
                                    <th scope="colgroup" colspan="3" class="ep-price-table__brand-head ep-price-table__brand-head--weichai">
                                        {$t('power_centers_page.price_group_weichai')}
                                    </th>
                                {/if}
                                {#if showMwm}
                                    <th scope="colgroup" colspan="3" class="ep-price-table__brand-head ep-price-table__brand-head--mwm">
                                        {$t('power_centers_page.price_group_mwm')}
                                    </th>
                                {/if}
                            </tr>
                            <tr class="ep-price-table__sub-row">
                                {#if showWeichai}
                                    <th scope="col" class="ep-price-table__sub-head ep-price-table__sub-head--weichai">
                                        {$t('power_centers_page.price_col_supply')}
                                        <span>{$t('power_centers_page.price_unit')}</span>
                                    </th>
                                    <th scope="col" class="ep-price-table__sub-head ep-price-table__sub-head--weichai">
                                        {$t('power_centers_page.price_col_project')}
                                        <span>{$t('power_centers_page.price_unit')}</span>
                                    </th>
                                    <th scope="col" class="ep-price-table__sub-head ep-price-table__sub-head--weichai ep-price-table__group-end">
                                        {$t('power_centers_page.price_col_mount')}
                                        <span>{$t('power_centers_page.price_unit')}</span>
                                    </th>
                                {/if}
                                {#if showMwm}
                                    <th scope="col" class="ep-price-table__sub-head ep-price-table__sub-head--mwm">
                                        {$t('power_centers_page.price_col_supply')}
                                        <span>{$t('power_centers_page.price_unit')}</span>
                                    </th>
                                    <th scope="col" class="ep-price-table__sub-head ep-price-table__sub-head--mwm">
                                        {$t('power_centers_page.price_col_project')}
                                        <span>{$t('power_centers_page.price_unit')}</span>
                                    </th>
                                    <th scope="col" class="ep-price-table__sub-head ep-price-table__sub-head--mwm">
                                        {$t('power_centers_page.price_col_mount')}
                                        <span>{$t('power_centers_page.price_unit')}</span>
                                    </th>
                                {/if}
                            </tr>
                        </thead>
                        <tbody>
                            {#each gpuPriceRows as row}
                                <tr
                                    class:is-selected={selectedPower === row.power}
                                    on:click={() => toggleRow(row.power)}
                                >
                                    <th scope="row" class="ep-price-table__power-cell">
                                        <span class="ep-power-pill">
                                            {formatPower(row.power, currentLocale)}
                                            <small>{$t('power_centers_page.price_kw')}</small>
                                        </span>
                                    </th>
                                    {#if showWeichai}
                                        <td
                                            class="ep-price-table__num ep-price-table__num--primary"
                                            data-label="{$t('power_centers_page.price_col_supply_weichai')}"
                                        >
                                            {formatPrice(row.wSupply, currentLocale)}
                                        </td>
                                        <td
                                            class="ep-price-table__num"
                                            data-label="{$t('power_centers_page.price_col_project_weichai')}"
                                        >
                                            {formatPrice(row.wProject, currentLocale)}
                                        </td>
                                        <td
                                            class="ep-price-table__num ep-price-table__group-end"
                                            data-label="{$t('power_centers_page.price_col_mount_weichai')}"
                                        >
                                            {formatPrice(row.wMount, currentLocale)}
                                        </td>
                                    {/if}
                                    {#if showMwm}
                                        <td
                                            class="ep-price-table__num ep-price-table__num--primary"
                                            data-label="{$t('power_centers_page.price_col_supply_mwm')}"
                                        >
                                            {formatPrice(row.mSupply, currentLocale)}
                                        </td>
                                        <td
                                            class="ep-price-table__num"
                                            data-label="{$t('power_centers_page.price_col_project_mwm')}"
                                        >
                                            {formatPrice(row.mProject, currentLocale)}
                                        </td>
                                        <td
                                            class="ep-price-table__num"
                                            data-label="{$t('power_centers_page.price_col_mount_mwm')}"
                                        >
                                            {formatPrice(row.mMount, currentLocale)}
                                        </td>
                                    {/if}
                                </tr>
                            {/each}
                        </tbody>
                    </table>
                </div>

                <div class="ep-price-footer">
                    <div class="ep-price-footer__info">
                        {#if selectedPower}
                            <span class="ep-selected-badge">
                                {$t('power_centers_page.price_selected_prefix')}
                                <strong>{formatPower(selectedPower, currentLocale)} {$t('power_centers_page.price_kw')}</strong>
                            </span>
                        {:else}
                            <p class="ep-price-footer__hint">{$t('power_centers_page.price_cta_hint')}</p>
                        {/if}
                    </div>
                    <div class="ep-price-footer__cta">
                        <Modal>
                            <div slot="trigger" let:open>
                                <button
                                    type="button"
                                    class="button is-primary is-medium is-raunded ep-cta-btn ep-cta-btn--sm"
                                    on:click={() => { priceSubmitted = false; open(); }}
                                >
                                    {$t('power_centers_page.price_cta_button')}
                                </button>
                            </div>
                            <div slot="content" class="modal-content" let:store={{ close }}>
                                <div class="box">
                                    {#if priceSubmitted}
                                        <div class="notification is-light is-success">
                                            <button type="button" class="delete" on:click={close}></button>
                                            {$t('form.request_accepted')}
                                        </div>
                                    {:else}
                                        <h3 class="title is-4 mb-4">
                                            {$t('power_centers_page.modal_title_kp')}
                                            {#if selectedPower}
                                                ({formatPower(selectedPower, currentLocale)} {$t('power_centers_page.price_kw')})
                                            {/if}
                                        </h3>
                                        <ContactForm
                                            lead={priceLead}
                                            on:success={() => { reachGoal(); priceSubmitted = true; }}
                                        />
                                    {/if}
                                </div>
                            </div>
                        </Modal>
                    </div>
                </div>
            </div>

            <p class="ep-footnote">{$t('power_centers_page.price_note')}</p>
        </div>
    </section>

    <!-- 6. INDEPENDENT ENERGY + GENERATED ENERGY CARD -->
    <section class="ep-section ep-section--white">
        <div class="ep-fluid">
            <h2 class="title titlefor ep-heading">{$t('power_centers_page.independent_title')}</h2>

            <div class="ep-split">
                <div class="ep-split__text">
                    <p>{$t('power_centers_page.independent_p1')}</p>
                    <p>{$t('power_centers_page.independent_p2')}</p>
                </div>

                <aside class="ep-energy-card">
                    <h3 class="ep-energy-card__heading">{$t('power_centers_page.energy_card_title')}</h3>
                    <ul class="ep-energy-list">
                        <li>
                            <strong>{$t('power_centers_page.energy_1_title')}</strong>
                            <span>{$t('power_centers_page.energy_1_sub')}</span>
                        </li>
                        <li>
                            <strong>{$t('power_centers_page.energy_2_title')}</strong>
                            <span>{$t('power_centers_page.energy_2_sub')}</span>
                        </li>
                        <li>
                            <strong>{$t('power_centers_page.energy_3_title')}</strong>
                            <span>{$t('power_centers_page.energy_3_sub')}</span>
                        </li>
                    </ul>
                </aside>
            </div>
        </div>
    </section>

    <!-- 7. COGENERATION SCHEME -->
    <section class="ep-section ep-section--white ep-section--pt-tight">
        <div class="ep-fluid">
            <h2 class="title titlefor ep-heading ep-heading--compact">{$t('power_centers_page.scheme_title')}</h2>
            <p class="ep-lead mb-5">{$t('power_centers_page.scheme_subtitle')}</p>
            <CogenerationScheme />
        </div>
    </section>

    <!-- 8. COGENERATION EFFICIENCY -->
    <section class="ep-section ep-section--gray">
        <div class="ep-fluid">
            <h2 class="title titlefor ep-heading">{$t('power_centers_page.eff_title')}</h2>
            <div class="ep-prose">
                <p>{$t('power_centers_page.eff_p1')}</p>
                <p>{$t('power_centers_page.eff_p2')}</p>
                <p>{$t('power_centers_page.eff_p3')}</p>
            </div>
        </div>
    </section>

    <!-- 9. DESIGN SCOPE -->
    <section class="ep-section ep-section--white">
        <div class="ep-fluid">
            <h2 class="title titlefor ep-heading">{$t('power_centers_page.design_title')}</h2>
            <p class="ep-design-lead">{$t('power_centers_page.design_lead')}</p>
            <ul class="ep-check-list">
                {#each designItems as item}
                    <li>
                        <span class="ep-check-icon" aria-hidden="true">
                            <svg viewBox="0 0 24 24" width="24" height="24" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <circle cx="12" cy="12" r="10.25" stroke="#f60" stroke-width="1.8" />
                                <path d="M7.5 12.3L10.6 15.4L16.8 8.8" stroke="#f60" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
                            </svg>
                        </span>
                        <span class="ep-check-text">{item}</span>
                    </li>
                {/each}
            </ul>
        </div>
    </section>

    <!-- 10. WORK ALGORITHM (12 STEPS — matches site .logic__item timeline) -->
    <section class="ep-section ep-section--gray">
        <div class="ep-fluid">
            <div class="text-center ep-section-head">
                <h2 class="title titlefor ep-heading ep-heading--compact has-text-centered">
                    {$t('power_centers_page.algo_title')}
                </h2>
                <p class="ep-lead has-text-centered">{$t('power_centers_page.algo_subtitle')}</p>
            </div>

            <ol class="ep-logic-grid">
                {#each algoSteps as step}
                    <li class="ep-logic-item">
                        <span class="ep-logic-num">{step.num}</span>
                        <p class="ep-logic-text">{step.title}</p>
                    </li>
                {/each}
            </ol>
        </div>
    </section>

    <!-- 11. BOTTOM DARK CTA BANNER -->
    <section class="ep-cta-banner">
        <div class="ep-fluid ep-cta-banner__inner">
            <div class="ep-cta-banner__text">
                <h2 class="title has-text-white has-text-weight-normal ep-cta-banner__title">
                    {$t('power_centers_page.cta_title')}
                </h2>
                <div class="ep-cta-banner__contacts">
                    <a rel="external" href="tel:+74957907697" class="ep-cta-banner__link callibri_phone zphone">
                        <Icon icon={faPhone} />
                        <span>+7 (495) 790-76-97</span>
                    </a>
                    <span class="ep-cta-banner__dot" aria-hidden="true">·</span>
                    <a href="mailto:info@energy-plus.biz" class="ep-cta-banner__link">
                        info@energy-plus.biz
                    </a>
                </div>
            </div>

            <div class="ep-cta-banner__action">
                <Modal>
                    <div slot="trigger" let:open>
                        <button
                            type="button"
                            class="button is-primary is-large is-raunded ep-cta-btn"
                            on:click={() => { bottomSubmitted = false; open(); }}
                        >
                            {$t('power_centers_page.cta_button')}
                        </button>
                    </div>
                    <div slot="content" class="modal-content" let:store={{ close }}>
                        <div class="box">
                            {#if bottomSubmitted}
                                <div class="notification is-light is-success">
                                    <button type="button" class="delete" on:click={close}></button>
                                    {$t('form.request_accepted')}
                                </div>
                            {:else}
                                <h3 class="title is-4 mb-4">{$t('power_centers_page.modal_title_discuss')}</h3>
                                <ContactForm
                                    lead={{ title: 'Энергоцентры: Обсудить проект', comments: 'Заявка с нижнего баннера страницы Проектирование энергоцентров' }}
                                    on:success={() => { reachGoal(); bottomSubmitted = true; }}
                                />
                            {/if}
                        </div>
                    </div>
                </Modal>
            </div>
        </div>
    </section>
</main>

<style lang="scss">
    /* Site design tokens matching variables.scss, global.scss, project-carousel.scss, and proektirovanie-avtonomnyh-kotelnyh.svelte */
    $ep-primary: #f86923;
    $ep-orange: #f60;
    $ep-dark: #353535;
    $ep-dark-deep: #2b2b2b;
    $ep-text: #383838;
    $ep-heading: #222222;
    $ep-muted: #555555;
    $ep-bg-gray: #f2f2f2;
    $ep-bg-soft: #fbfbfb;
    $ep-border: #ededed;
    $ep-border-strong: #dbdbdb;

    .ep-page {
        color: $ep-text;
        line-height: 1.8;
        background-color: #ffffff;
    }

    .ep-fluid {
        width: 100%;
    }

    .ep-section {
        padding: 5.25rem 4.5rem 4.25rem;

        &--white {
            background-color: #ffffff;
        }

        &--gray {
            background-color: $ep-bg-gray;
        }

        &--tight {
            padding: 3rem 4.5rem;
        }

        &--pt-tight {
            padding-top: 2.5rem;
        }

        @media (max-width: 1024px) {
            padding: 4.5rem 3rem 3.75rem;

            &--tight {
                padding: 2.5rem 3rem;
            }

            &--pt-tight {
                padding-top: 2.25rem;
            }
        }

        @media (max-width: 768px) {
            padding: 4rem 1rem 3rem;

            &--tight {
                padding: 2rem 1rem;
            }

            &--pt-tight {
                padding-top: 2rem;
            }
        }
    }

    /* Section headings: matches global .title + .titlefor + proektirovanie-avtonomnyh-kotelnyh h2 */
    .ep-heading {
        font-size: 34px;
        font-weight: 500;
        color: $ep-heading;
        line-height: 1.25;
        text-transform: uppercase;
        margin: 0 0 2rem;
        padding-bottom: 0;

        &--compact {
            margin-bottom: 0.75rem;
        }

        @media (max-width: 768px) {
            font-size: 26px;
            margin-bottom: 1.5rem;

            &--compact {
                margin-bottom: 0.65rem;
            }
        }
    }

    .ep-section-head {
        margin-bottom: 2.75rem;
    }

    .ep-lead {
        font-size: 18px;
        color: $ep-text;
        line-height: 1.65;
        margin: 0;

        @media (max-width: 768px) {
            font-size: 16px;
        }
    }

    .ep-footnote {
        font-size: 15px;
        color: $ep-muted;
        margin-top: 1rem;
        line-height: 1.6;
    }

    /* Site pill buttons: matches .button.is-primary.is-raunded on reference page */
    .is-raunded {
        border-radius: 30px;
    }

    .ep-cta-btn {
        border-radius: 30px;
        font-size: 1.25rem;
        font-weight: 400;
        height: auto;
        padding: 0.65em 2.2em;
        transition: background-color 0.2s ease, box-shadow 0.2s ease;

        &:hover {
            box-shadow: 0 3px 20px rgba(255, 102, 0, 0.35);
        }

        &--sm {
            font-size: 1.1rem;
            padding: 0.6em 1.9em;
        }

        @media (max-width: 480px) {
            width: 100%;
            font-size: 1.05rem;
            padding: 0.65em 1.5em;
        }
    }

    /* ===== 1. HERO ===== */
    .ep-hero {
        position: relative;
        background-color: $ep-dark;
        background-image: url('/images/energocentri/hero-bg.jpg');
        background-position: right center;
        background-size: cover;
        background-repeat: no-repeat;
        overflow: hidden;

        @media (max-width: 768px) {
            background-position: 78% center;
        }
    }

    .ep-hero__overlay {
        position: absolute;
        inset: 0;
        background: linear-gradient(
            90deg,
            rgba(38, 38, 38, 0.88) 0%,
            rgba(38, 38, 38, 0.74) 48%,
            rgba(38, 38, 38, 0.14) 100%
        );

        @media (max-width: 768px) {
            background: rgba(38, 38, 38, 0.78);
        }
    }

    .ep-hero__body {
        position: relative;
        z-index: 2;
        padding: 6.5rem 4.5rem 5rem;

        @media (max-width: 1024px) {
            padding: 5.5rem 3rem 4rem;
        }

        @media (max-width: 768px) {
            padding: 4.5rem 1rem 3.5rem;
        }
    }

    .ep-hero__content {
        color: #ffffff;
    }

    .ep-hero__title {
        font-size: 40px;
        font-weight: 400;
        line-height: 1.2;
        text-transform: uppercase;
        margin: 0 0 1.1rem;
        padding-bottom: 0;

        @media (max-width: 768px) {
            font-size: 30px;
        }
    }

    .ep-hero__subtitle {
        font-size: 22px;
        font-weight: 400;
        color: #ffffff;
        line-height: 1.4;
        margin: 0 0 0.85rem;

        @media (max-width: 768px) {
            font-size: 19px;
        }
    }

    .ep-hero__desc {
        font-size: 18px;
        font-weight: 400;
        color: rgba(255, 255, 255, 0.9);
        line-height: 1.65;
        margin: 0 0 1.15rem;
        max-width: 560px;

        @media (max-width: 768px) {
            font-size: 16px;
        }
    }

    .ep-hero__badge {
        display: inline-block;
        border-left: 3px solid $ep-orange;
        padding: 2px 0 2px 12px;
        font-size: 14px;
        font-weight: 400;
        text-transform: uppercase;
        letter-spacing: 0.04em;
        color: rgba(255, 255, 255, 0.9);
        line-height: 1.4;
        margin: 0 0 1.9rem;
    }

    .ep-hero__phone {
        margin-top: 1.5rem;
        margin-bottom: 0;
        font-size: 1.25rem;
        font-weight: 400;

        a {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            color: #ffffff;
            text-decoration: none;

            &:hover {
                color: $ep-primary;
            }
        }
    }

    /* ===== 2. CALLOUT ===== */
    .ep-callout {
        background-color: $ep-bg-gray;
        border-left: 5px solid $ep-orange;
        border-radius: 4px;
        padding: 24px 28px;

        @media (max-width: 640px) {
            padding: 18px 16px;
        }
    }

    .ep-callout__title {
        font-size: 20px;
        font-weight: 500;
        color: $ep-heading;
        margin: 0 0 8px;
        line-height: 1.4;

        @media (max-width: 768px) {
            font-size: 18px;
        }
    }

    .ep-callout__text {
        font-size: 18px;
        color: $ep-text;
        margin: 0;
        line-height: 1.75;
        text-align: justify;

        @media (max-width: 768px) {
            font-size: 16px;
            text-align: left;
        }
    }

    /* ===== 3. 5 REASONS ===== */
    .ep-reasons-grid {
        display: grid;
        grid-template-columns: repeat(5, 1fr);
        gap: 20px;

        @media (max-width: 1120px) {
            grid-template-columns: repeat(3, 1fr);
        }

        @media (max-width: 700px) {
            grid-template-columns: repeat(2, 1fr);
        }

        @media (max-width: 480px) {
            grid-template-columns: 1fr;
        }
    }

    .ep-reason-card {
        background: #ffffff;
        border: 1px solid $ep-border;
        border-radius: 6px;
        padding: 22px 18px;
        margin-bottom: 0;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.04);
    }

    .ep-reason-card__num {
        width: 38px;
        height: 38px;
        border-radius: 50%;
        border: 2px solid $ep-orange;
        color: $ep-orange;
        font-size: 14px;
        font-weight: 600;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-bottom: 14px;
    }

    .ep-reason-card__title {
        font-size: 17px;
        font-weight: 500;
        color: $ep-heading;
        line-height: 1.35;
        margin: 0 0 8px;
        overflow-wrap: break-word;
        hyphens: auto;
    }

    .ep-reason-card__text {
        font-size: 15px;
        color: $ep-muted;
        line-height: 1.55;
        margin: 0;
    }

    /* ===== 4. SELECTION TABLE ===== */
    .ep-table-wrapper {
        overflow-x: auto;
        max-width: 100%;
        border-radius: 6px;

        &:focus-visible {
            outline: 2px solid $ep-orange;
            outline-offset: 2px;
        }
    }

    .ep-table-wrapper--selection {
        border: 1px solid $ep-border-strong;
        background: #ffffff;
    }

    .ep-selection-table {
        width: 100%;
        border-collapse: separate;
        border-spacing: 0;
        font-size: 15.5px;
        background: #ffffff;

        thead {
            position: sticky;
            top: 0;
            z-index: 2;

            th {
                background-color: $ep-primary;
                color: #ffffff;
                font-weight: 500;
                font-size: 15.5px;
                text-align: center;
                padding: 15px 14px;
                border-right: 1px solid rgba(255, 255, 255, 0.25);
                vertical-align: middle;

                &:last-child {
                    border-right: none;
                }
            }
        }

        tbody {
            tr {
                transition: background-color 0.15s ease;

                &:hover {
                    background-color: #fff6f0;
                }

                &:last-child th,
                &:last-child td {
                    border-bottom: none;
                }
            }

            th,
            td {
                padding: 14px 16px;
                border-bottom: 1px solid $ep-border;
                border-right: 1px solid $ep-border;
                vertical-align: middle;
                line-height: 1.5;
                color: $ep-text;

                &:last-child {
                    border-right: none;
                }
            }

            th.ep-selection-table__task {
                background-color: $ep-bg-soft;
                font-weight: 500;
                color: $ep-heading;
                text-align: left;
                width: 22%;
            }
        }
    }

    /* ===== 5. GPU PRICE LIST ===== */
    #price-list {
        scroll-margin-top: 4.5rem;
    }

    .ep-price-header {
        display: flex;
        align-items: flex-end;
        justify-content: space-between;
        gap: 24px;
        margin-bottom: 24px;
        flex-wrap: wrap;
    }

    .ep-price-header__text {
        flex: 1 1 520px;
        max-width: 900px;
    }

    .ep-brand-tabs {
        display: inline-flex;
        background: #e2e2e2;
        padding: 4px;
        border-radius: 30px;
        gap: 4px;
        flex-wrap: wrap;
        max-width: 100%;

        @media (max-width: 480px) {
            flex-wrap: nowrap;
            width: 100%;
            gap: 2px;
            padding: 3px;
        }
    }

    .ep-brand-tab {
        border: none;
        background: transparent;
        color: $ep-text;
        font-size: 14.5px;
        font-weight: 500;
        padding: 8px 18px;
        border-radius: 30px;
        cursor: pointer;
        transition: all 0.2s ease;
        white-space: nowrap;

        @media (max-width: 480px) {
            flex: 1 1 auto;
            font-size: 12px;
            padding: 8px 8px;
            text-align: center;
        }

        &:hover {
            color: $ep-heading;
        }

        &.is-active {
            background: #ffffff;
            color: $ep-heading;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.08);
        }

        &--weichai.is-active {
            background: $ep-primary;
            color: #ffffff;
        }

        &--mwm.is-active {
            background: $ep-dark;
            color: #ffffff;
        }
    }

    .ep-price-card {
        background: #ffffff;
        border: 1px solid $ep-border-strong;
        border-radius: 6px;
        box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
        overflow: hidden;
    }

    .ep-table-wrapper--price {
        border-radius: 0;
        max-height: 75vh;
    }

    .ep-price-table {
        width: 100%;
        border-collapse: separate;
        border-spacing: 0;
        font-size: 15.5px;
        font-variant-numeric: tabular-nums;
        background: #ffffff;

        thead {
            position: sticky;
            top: 0;
            z-index: 3;
        }

        .ep-price-table__power-head {
            background-color: $ep-dark-deep;
            color: #ffffff;
            font-weight: 500;
            font-size: 15px;
            text-align: left;
            padding: 15px 20px;
            vertical-align: middle;
            border-right: 1px solid rgba(255, 255, 255, 0.14);
            min-width: 155px;
            position: sticky;
            left: 0;
            z-index: 4;
        }

        .ep-price-table__brand-head {
            color: #ffffff;
            font-weight: 500;
            font-size: 16px;
            text-transform: uppercase;
            text-align: center;
            padding: 12px 16px;
            letter-spacing: 0.02em;

            &--weichai {
                background-color: $ep-primary;
                border-right: 2px solid #ffffff;
            }

            &--mwm {
                background-color: $ep-dark;
            }
        }

        .ep-price-table__sub-head {
            font-size: 13.5px;
            font-weight: 600;
            text-align: right;
            padding: 11px 16px;
            line-height: 1.3;
            border-bottom: 1px solid $ep-border-strong;
            white-space: nowrap;

            span {
                display: block;
                font-size: 12px;
                font-weight: 400;
                opacity: 0.8;
                margin-top: 2px;
            }

            &--weichai {
                background-color: #fff2ea;
                color: #9c3b09;
                border-right: 1px solid #f4dfd2;
            }

            &--mwm {
                background-color: #efefef;
                color: $ep-dark;
                border-right: 1px solid #dedede;

                &:last-child {
                    border-right: none;
                }
            }
        }

        .ep-price-table__group-end {
            border-right: 2px solid #c9c9c9 !important;
        }

        &.is-single-brand .ep-price-table__group-end {
            border-right: none !important;
        }

        tbody {
            tr {
                cursor: pointer;
                transition: background-color 0.14s ease;

                &:nth-child(even) {
                    background-color: $ep-bg-soft;

                    th.ep-price-table__power-cell {
                        background-color: $ep-bg-soft;
                    }
                }

                &:hover {
                    background-color: #fff4ec;

                    th.ep-price-table__power-cell {
                        background-color: #fff4ec;
                    }
                }

                &.is-selected {
                    background-color: #ffe8d9;

                    th.ep-price-table__power-cell {
                        background-color: #ffe8d9;
                    }

                    .ep-power-pill {
                        background-color: $ep-primary;
                        color: #ffffff;
                        border-color: $ep-primary;

                        small {
                            color: rgba(255, 255, 255, 0.92);
                        }
                    }
                }

                &:last-child th,
                &:last-child td {
                    border-bottom: none;
                }
            }

            th.ep-price-table__power-cell {
                position: sticky;
                left: 0;
                z-index: 2;
                background-color: #ffffff;
                padding: 12px 20px;
                border-bottom: 1px solid $ep-border;
                border-right: 1px solid $ep-border-strong;
                text-align: left;
                vertical-align: middle;
                white-space: nowrap;
            }

            td.ep-price-table__num {
                padding: 12px 16px;
                text-align: right;
                vertical-align: middle;
                border-bottom: 1px solid $ep-border;
                border-right: 1px solid $ep-border;
                color: $ep-text;
                font-weight: 400;
                white-space: nowrap;

                &:last-child {
                    border-right: none;
                }

                &--primary {
                    font-weight: 600;
                    color: $ep-heading;
                }
            }
        }
    }

    .ep-power-pill {
        display: inline-flex;
        align-items: baseline;
        gap: 5px;
        font-weight: 600;
        font-size: 15px;
        color: $ep-dark;
        background-color: $ep-bg-gray;
        border: 1px solid $ep-border-strong;
        padding: 4px 12px;
        border-radius: 4px;
        transition: all 0.16s ease;

        small {
            font-size: 12.5px;
            font-weight: 400;
            color: $ep-muted;
        }
    }

    .ep-price-footer {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 20px;
        padding: 18px 24px;
        background: $ep-bg-soft;
        border-top: 1px solid $ep-border-strong;
        flex-wrap: wrap;

        @media (max-width: 640px) {
            padding: 16px;
        }
    }

    .ep-price-footer__hint {
        margin: 0;
        font-size: 15.5px;
        color: $ep-muted;
    }

    .ep-selected-badge {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        font-size: 16px;
        color: $ep-heading;
        background: #fff2ea;
        border: 1px solid #f5cdb5;
        padding: 7px 14px;
        border-radius: 4px;

        strong {
            color: $ep-primary;
            font-weight: 600;
        }
    }

    /* ===== 6. SPLIT INDEPENDENT ENERGY ===== */
    .ep-split {
        display: grid;
        grid-template-columns: 1.35fr 0.95fr;
        gap: 44px;
        align-items: center;

        @media (max-width: 900px) {
            grid-template-columns: 1fr;
            gap: 28px;
        }
    }

    .ep-split__text p {
        font-size: 18px;
        color: $ep-text;
        margin: 0 0 18px;
        line-height: 1.8;
        text-align: justify;

        &:last-child {
            margin-bottom: 0;
        }

        @media (max-width: 768px) {
            font-size: 16px;
            text-align: left;
        }
    }

    .ep-energy-card {
        background-color: $ep-dark;
        color: #ffffff;
        border-radius: 6px;
        padding: 28px 30px;
    }

    .ep-energy-card__heading {
        font-size: 17px;
        font-weight: 500;
        letter-spacing: 0.04em;
        text-transform: uppercase;
        color: #ffffff;
        margin: 0 0 22px;
    }

    .ep-energy-list {
        list-style: none;
        margin: 0;
        padding: 0;
        display: flex;
        flex-direction: column;
        gap: 18px;

        li {
            border-left: 3px solid $ep-orange;
            padding-left: 16px;

            strong {
                display: block;
                font-size: 18px;
                font-weight: 500;
                color: #ffffff;
                line-height: 1.35;
                margin-bottom: 2px;
            }

            span {
                display: block;
                font-size: 15px;
                color: #d5d5d5;
                line-height: 1.45;
            }
        }
    }

    /* ===== 8. EFFICIENCY PROSE ===== */
    .ep-prose {
        max-width: 100%;

        p {
            font-size: 18px;
            color: $ep-text;
            line-height: 1.8;
            margin: 0 0 16px;
            text-align: justify;

            &:last-child {
                margin-bottom: 0;
            }

            @media (max-width: 768px) {
                font-size: 16px;
                text-align: left;
            }
        }
    }

    /* ===== 9. DESIGN SCOPE CHECK LIST (matches reference page) ===== */
    .ep-design-lead {
        font-size: 18px;
        font-weight: 500;
        color: $ep-heading;
        margin: 0 0 24px;
        line-height: 1.6;
    }

    .ep-check-list {
        list-style: none;
        padding: 0;
        margin: 0;
        display: flex;
        flex-direction: column;
        gap: 18px;
        max-width: 100%;

        li {
            display: flex;
            align-items: flex-start;
            gap: 14px;
            font-size: 18px;
            color: $ep-text;
            line-height: 1.65;

            @media (max-width: 768px) {
                font-size: 16px;
            }
        }
    }

    .ep-check-icon {
        flex: 0 0 24px;
        width: 24px;
        height: 24px;
        margin-top: 3px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
    }

    .ep-check-text {
        flex: 1;
    }

    /* ===== 10. 12-STEP TIMELINE (matches site .logic__item style) ===== */
    .ep-logic-grid {
        list-style: none;
        margin: 0;
        padding: 0;
        scroll-margin-top: 5rem;
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        row-gap: 38px;
        column-gap: 0;

        @media (max-width: 1024px) {
            grid-template-columns: repeat(3, 1fr);
        }

        @media (max-width: 680px) {
            grid-template-columns: repeat(2, 1fr);
            row-gap: 30px;
        }

        @media (max-width: 460px) {
            grid-template-columns: 1fr;
            row-gap: 24px;
        }
    }

    .ep-logic-item {
        position: relative;
        padding: 0 14px;
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;

        /* Horizontal dashed connector matching proektirovanie-avtonomnyh-kotelnyh.svelte */
        &::after {
            content: '';
            display: block;
            position: absolute;
            top: 21px;
            left: 50%;
            width: 100%;
            border-bottom: 2px dashed $ep-text;
            opacity: 0.4;
            z-index: 0;
        }

        &:nth-child(4n)::after,
        &:last-child::after {
            display: none;
        }

        @media (max-width: 1024px) {
            &:nth-child(4n)::after {
                display: block;
            }
            &:nth-child(3n)::after,
            &:last-child::after {
                display: none;
            }
        }

        @media (max-width: 680px) {
            &:nth-child(3n)::after {
                display: block;
            }
            &:nth-child(2n)::after,
            &:last-child::after {
                display: none;
            }
        }

        @media (max-width: 460px) {
            &::after {
                display: none !important;
            }
        }
    }

    .ep-logic-num {
        position: relative;
        z-index: 1;
        width: 44px;
        height: 44px;
        border-radius: 50%;
        background: #ffffff;
        border: 4px solid $ep-orange;
        color: $ep-dark;
        font-size: 15px;
        font-weight: 600;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-bottom: 14px;
        flex-shrink: 0;
    }

    .ep-logic-text {
        font-size: 16px;
        font-weight: 400;
        color: $ep-heading;
        line-height: 1.45;
        margin: 0;
        max-width: 220px;
    }

    /* ===== 11. BOTTOM DARK CTA BANNER ===== */
    .ep-cta-banner {
        background-color: $ep-dark;
        color: #ffffff;
        padding: 3.5rem 4.5rem;

        @media (max-width: 1024px) {
            padding: 3rem 3rem;
        }

        @media (max-width: 768px) {
            padding: 2.75rem 1rem;
        }
    }

    .ep-cta-banner__inner {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 24px;
        flex-wrap: wrap;
    }

    .ep-cta-banner__title {
        font-size: 32px;
        font-weight: 400;
        text-transform: uppercase;
        color: #ffffff;
        margin: 0 0 10px;
        padding-bottom: 0;
        line-height: 1.25;

        @media (max-width: 640px) {
            font-size: 24px;
        }
    }

    .ep-cta-banner__contacts {
        display: flex;
        align-items: center;
        gap: 12px;
        flex-wrap: wrap;
        font-size: 18px;
        color: #d5d5d5;
    }

    .ep-cta-banner__link {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        color: #ffffff;
        text-decoration: none;
        transition: color 0.15s ease;

        &:hover {
            color: $ep-primary;
        }
    }

    .ep-cta-banner__dot {
        color: #8c8c8c;
    }

    /* ===== RESPONSIVE STACKED CARDS FOR TABLES ===== */
    @media (max-width: 720px) {
        .ep-table-wrapper--selection {
            border: none;
            background: transparent;
        }

        .ep-selection-table {
            display: block;
            background: transparent;

            thead {
                display: none;
            }

            tbody,
            tr,
            th,
            td {
                display: block;
                width: 100%;
            }

            tbody tr {
                margin-bottom: 14px;
                border: 1px solid $ep-border-strong;
                border-radius: 6px;
                overflow: hidden;
                background: #ffffff;
            }

            tbody th.ep-selection-table__task {
                width: 100%;
                background: $ep-primary;
                color: #ffffff;
                padding: 12px 14px;
                border-right: none;
                border-bottom: none;
            }

            tbody td {
                padding: 10px 14px;
                border-right: none;
                border-bottom: 1px solid $ep-border;

                &::before {
                    content: attr(data-label);
                    display: block;
                    font-size: 12px;
                    font-weight: 600;
                    text-transform: uppercase;
                    letter-spacing: 0.03em;
                    color: $ep-muted;
                    margin-bottom: 3px;
                }
            }
        }
    }

    @media (max-width: 680px) {
        .ep-table-wrapper--price {
            max-height: none;
        }

        .ep-price-table {
            display: block;

            thead {
                display: none;
            }

            tbody,
            tr,
            th,
            td {
                display: block;
                width: 100%;
            }

            tbody tr {
                margin: 12px;
                width: auto;
                border: 1px solid $ep-border-strong;
                border-radius: 6px;
                overflow: hidden;
                background: #ffffff;
            }

            tbody th.ep-price-table__power-cell {
                position: static;
                background: $ep-dark !important;
                padding: 11px 14px;
                border-right: none;
                border-bottom: none;

                .ep-power-pill {
                    background: rgba(255, 255, 255, 0.12);
                    border-color: rgba(255, 255, 255, 0.25);
                    color: #ffffff;

                    small {
                        color: #dcdcdc;
                    }
                }
            }

            tbody td.ep-price-table__num {
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 12px;
                text-align: right;
                padding: 10px 14px;
                border-right: none !important;
                white-space: normal;

                &::before {
                    content: attr(data-label);
                    font-size: 13.5px;
                    font-weight: 500;
                    color: $ep-muted;
                    text-align: left;
                }
            }
        }
    }
</style>
