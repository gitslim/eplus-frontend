<script context="module">
    import SvelteSeo from 'svelte-seo'
</script>

<script>
    import { t } from 'svelte-i18n'
    import { session } from '$app/stores'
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
            title: $t(`power_centers_page.algo_${n}`),
            showArrow: n % 4 !== 0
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
    <section class="ep-hero">
        <div class="ep-hero__overlay"></div>
        <div class="ep-container ep-hero__inner">
            <div class="ep-hero__content">
                <span class="ep-hero__badge">{$t('power_centers_page.hero_badge')}</span>
                <h2 class="ep-hero__title">{$t('power_centers_page.hero_title')}</h2>
                <p class="ep-hero__subtitle">{$t('power_centers_page.hero_subtitle')}</p>
                <p class="ep-hero__desc">{$t('power_centers_page.hero_desc')}</p>
                <div class="ep-hero__actions">
                    <Modal>
                        <div slot="trigger" let:open>
                            <button
                                type="button"
                                class="ep-btn-primary"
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
            </div>
        </div>
    </section>

    <!-- 2. TREND CALLOUT -->
    <section class="ep-section ep-section--white ep-section--tight">
        <div class="ep-container">
            <div class="ep-callout">
                <p class="ep-callout__title">{$t('power_centers_page.trend_title')}</p>
                <p class="ep-callout__text">{$t('power_centers_page.trend_text')}</p>
            </div>
        </div>
    </section>

    <!-- 3. 5 REASONS -->
    <section class="ep-section ep-section--gray">
        <div class="ep-container">
            <div class="ep-accent-bar"></div>
            <h2 class="ep-heading">{$t('power_centers_page.reasons_title')}</h2>
            <div class="ep-reasons-grid">
                {#each reasons as item}
                    <article class="ep-reason-card">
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
        <div class="ep-container">
            <div class="ep-accent-bar"></div>
            <h2 id="selection-table-heading" class="ep-heading">{$t('power_centers_page.selection_title')}</h2>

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

    <!-- 5. GPU PRICE LIST (REPLACES CALCULATOR) -->
    <section id="price-list" class="ep-section ep-section--gray">
        <div class="ep-container">
            <div class="ep-price-header">
                <div class="ep-price-header__text">
                    <div class="ep-accent-bar"></div>
                    <h2 id="gpu-price-heading" class="ep-heading ep-heading--compact">
                        {$t('power_centers_page.price_title')}
                    </h2>
                    <p class="ep-lead-muted">{$t('power_centers_page.price_subtitle')}</p>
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
                                    class="ep-btn-primary ep-btn-primary--sm"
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
        <div class="ep-container">
            <div class="ep-accent-bar"></div>
            <h2 class="ep-heading">{$t('power_centers_page.independent_title')}</h2>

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
    <section class="ep-section ep-section--white ep-section--pt0">
        <div class="ep-container">
            <div class="ep-accent-bar"></div>
            <h2 class="ep-heading ep-heading--compact">{$t('power_centers_page.scheme_title')}</h2>
            <p class="ep-lead-muted mb-5">{$t('power_centers_page.scheme_subtitle')}</p>
            <CogenerationScheme />
        </div>
    </section>

    <!-- 8. COGENERATION EFFICIENCY -->
    <section class="ep-section ep-section--gray">
        <div class="ep-container">
            <div class="ep-accent-bar"></div>
            <h2 class="ep-heading">{$t('power_centers_page.eff_title')}</h2>
            <div class="ep-prose">
                <p>{$t('power_centers_page.eff_p1')}</p>
                <p>{$t('power_centers_page.eff_p2')}</p>
                <p>{$t('power_centers_page.eff_p3')}</p>
            </div>
        </div>
    </section>

    <!-- 9. DESIGN SCOPE -->
    <section class="ep-section ep-section--white">
        <div class="ep-container">
            <div class="ep-accent-bar"></div>
            <h2 class="ep-heading">{$t('power_centers_page.design_title')}</h2>
            <p class="ep-design-lead">{$t('power_centers_page.design_lead')}</p>
            <ul class="ep-bullet-list">
                {#each designItems as item}
                    <li>{item}</li>
                {/each}
            </ul>
        </div>
    </section>

    <!-- 10. WORK ALGORITHM (12 STEPS) -->
    <section class="ep-section ep-section--gray">
        <div class="ep-container">
            <div class="ep-accent-bar"></div>
            <h2 class="ep-heading ep-heading--compact">{$t('power_centers_page.algo_title')}</h2>
            <p class="ep-lead-muted mb-5">{$t('power_centers_page.algo_subtitle')}</p>

            <ol class="ep-algo-grid">
                {#each algoSteps as step}
                    <li class="ep-algo-card" class:has-arrow={step.showArrow}>
                        <span class="ep-algo-card__num">{step.num}</span>
                        <span class="ep-algo-card__title">{step.title}</span>
                    </li>
                {/each}
            </ol>
        </div>
    </section>

    <!-- 11. BOTTOM DARK CTA BANNER -->
    <section class="ep-cta-banner">
        <div class="ep-container ep-cta-banner__inner">
            <div class="ep-cta-banner__text">
                <h2 class="ep-cta-banner__title">{$t('power_centers_page.cta_title')}</h2>
                <div class="ep-cta-banner__contacts">
                    <a rel="external" href="tel:+74957907697" class="ep-cta-banner__link callibri_phone zphone">
                        +7 (495) 790-76-97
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
                            class="ep-btn-primary"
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
    $ep-orange: #ff6600;
    $ep-orange-hover: #e85a00;
    $ep-dark: #1e2b37;
    $ep-dark-deep: #15202b;
    $ep-text: #1f2937;
    $ep-muted: #5b6573;
    $ep-bg-gray: #f6f7f9;
    $ep-border: #e2e6ed;

    .ep-page {
        color: $ep-text;
        line-height: 1.65;
        background-color: #ffffff;
    }

    .ep-container {
        width: 100%;
        max-width: 1240px;
        margin: 0 auto;
        padding: 0 24px;

        @media (max-width: 640px) {
            padding: 0 16px;
        }
    }

    .ep-section {
        padding: 64px 0;

        &--white {
            background-color: #ffffff;
        }

        &--gray {
            background-color: $ep-bg-gray;
        }

        &--tight {
            padding: 36px 0;
        }

        &--pt0 {
            padding-top: 12px;
        }

        @media (max-width: 768px) {
            padding: 44px 0;

            &--tight {
                padding: 28px 0;
            }

            &--pt0 {
                padding-top: 8px;
            }
        }
    }

    .ep-accent-bar {
        width: 44px;
        height: 4px;
        background-color: $ep-orange;
        border-radius: 2px;
        margin-bottom: 16px;
    }

    .ep-heading {
        font-size: 32px;
        font-weight: 800;
        color: #1a1f25;
        line-height: 1.2;
        margin: 0 0 28px;
        letter-spacing: -0.015em;

        &--compact {
            margin-bottom: 10px;
        }

        @media (max-width: 768px) {
            font-size: 25px;
            margin-bottom: 20px;

            &--compact {
                margin-bottom: 8px;
            }
        }
    }

    .ep-lead-muted {
        font-size: 16px;
        color: $ep-muted;
        margin: 0;
        line-height: 1.55;
    }

    .ep-footnote {
        font-size: 13.5px;
        color: #6b7280;
        margin-top: 14px;
        line-height: 1.5;
    }

    /* Primary pill CTA button */
    .ep-btn-primary {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        background-color: $ep-orange;
        color: #ffffff;
        font-size: 16px;
        font-weight: 700;
        border: none;
        border-radius: 999px;
        padding: 15px 36px;
        cursor: pointer;
        transition: background-color 0.2s ease, transform 0.15s ease, box-shadow 0.2s ease;
        box-shadow: 0 8px 22px rgba(255, 102, 0, 0.28);

        &:hover {
            background-color: $ep-orange-hover;
            transform: translateY(-1px);
            box-shadow: 0 10px 26px rgba(255, 102, 0, 0.38);
        }

        &:active {
            transform: translateY(0);
        }

        &:focus-visible {
            outline: 3px solid #ffffff;
            outline-offset: 2px;
        }

        &--sm {
            padding: 12px 28px;
            font-size: 15px;
        }
    }

    /* ===== 1. HERO ===== */
    .ep-hero {
        position: relative;
        background-color: $ep-dark;
        background-image: url('/images/energocentri/hero-bg.jpg');
        background-position: center;
        background-size: cover;
        background-repeat: no-repeat;
        min-height: 520px;
        display: flex;
        align-items: center;
        overflow: hidden;

        @media (max-width: 768px) {
            min-height: 440px;
        }
    }

    .ep-hero__overlay {
        position: absolute;
        inset: 0;
        background: linear-gradient(
            95deg,
            rgba(21, 32, 43, 0.92) 0%,
            rgba(21, 32, 43, 0.78) 48%,
            rgba(21, 32, 43, 0.42) 100%
        );
    }

    .ep-hero__inner {
        position: relative;
        z-index: 2;
        padding-top: 56px;
        padding-bottom: 56px;
    }

    .ep-hero__content {
        max-width: 650px;
        color: #ffffff;
    }

    .ep-hero__badge {
        display: inline-block;
        background-color: $ep-orange;
        color: #ffffff;
        font-size: 13.5px;
        font-weight: 700;
        line-height: 1.35;
        padding: 9px 18px;
        border-radius: 8px;
        margin-bottom: 22px;
        box-shadow: 0 6px 18px rgba(255, 102, 0, 0.3);
    }

    .ep-hero__title {
        font-size: 54px;
        font-weight: 800;
        color: #ffffff;
        line-height: 1.08;
        margin: 0 0 16px;
        letter-spacing: -0.02em;

        @media (max-width: 768px) {
            font-size: 38px;
        }
    }

    .ep-hero__subtitle {
        font-size: 24px;
        font-weight: 700;
        color: #f3f6fa;
        line-height: 1.32;
        margin: 0 0 14px;

        @media (max-width: 768px) {
            font-size: 20px;
        }
    }

    .ep-hero__desc {
        font-size: 16.5px;
        color: rgba(255, 255, 255, 0.86);
        line-height: 1.55;
        margin: 0 0 30px;
        max-width: 540px;
    }

    /* ===== 2. CALLOUT ===== */
    .ep-callout {
        background-color: $ep-bg-gray;
        border-left: 4px solid $ep-orange;
        border-radius: 10px;
        padding: 26px 30px;

        @media (max-width: 640px) {
            padding: 20px 18px;
        }
    }

    .ep-callout__title {
        font-size: 17px;
        font-weight: 700;
        color: #1a1f25;
        margin: 0 0 8px;
    }

    .ep-callout__text {
        font-size: 15.5px;
        color: #374151;
        margin: 0;
        line-height: 1.65;
    }

    /* ===== 3. 5 REASONS ===== */
    .ep-reasons-grid {
        display: grid;
        grid-template-columns: repeat(5, 1fr);
        gap: 18px;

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
        border: 1px solid #ebeff4;
        border-radius: 12px;
        padding: 22px 18px;
        box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);
        transition: transform 0.2s ease, box-shadow 0.2s ease;

        &:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 26px rgba(15, 23, 42, 0.08);
        }
    }

    .ep-reason-card__num {
        width: 38px;
        height: 38px;
        border-radius: 50%;
        border: 2px solid $ep-orange;
        color: $ep-orange;
        font-size: 14px;
        font-weight: 700;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-bottom: 16px;
    }

    .ep-reason-card__title {
        font-size: 15.5px;
        font-weight: 700;
        color: #1a1f25;
        line-height: 1.32;
        margin: 0 0 10px;
        overflow-wrap: break-word;
        hyphens: auto;
    }

    .ep-reason-card__text {
        font-size: 13.5px;
        color: $ep-muted;
        line-height: 1.5;
        margin: 0;
    }

    /* ===== 4. SELECTION TABLE ===== */
    .ep-table-wrapper {
        overflow-x: auto;
        max-width: 100%;
        border-radius: 12px;

        &:focus-visible {
            outline: 2px solid $ep-orange;
            outline-offset: 2px;
        }
    }

    .ep-table-wrapper--selection {
        border: 1px solid $ep-border;
        box-shadow: 0 6px 24px rgba(15, 23, 42, 0.05);
        background: #ffffff;
    }

    .ep-selection-table {
        width: 100%;
        border-collapse: separate;
        border-spacing: 0;
        font-size: 14.5px;
        background: #ffffff;

        thead {
            position: sticky;
            top: 0;
            z-index: 2;

            th {
                background-color: $ep-orange;
                color: #ffffff;
                font-weight: 700;
                font-size: 14.5px;
                text-align: center;
                padding: 16px 14px;
                border-right: 1px solid rgba(255, 255, 255, 0.22);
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
                    background-color: #fff9f5;
                }

                &:last-child th,
                &:last-child td {
                    border-bottom: none;
                }
            }

            th,
            td {
                padding: 15px 16px;
                border-bottom: 1px solid $ep-border;
                border-right: 1px solid #eef1f5;
                vertical-align: middle;
                line-height: 1.45;
                color: #2c3440;

                &:last-child {
                    border-right: none;
                }
            }

            th.ep-selection-table__task {
                background-color: #fafbfc;
                font-weight: 700;
                color: #1a1f25;
                text-align: left;
                width: 21%;
            }
        }
    }

    /* ===== 5. GPU PRICE LIST ===== */
    .ep-price-header {
        display: flex;
        align-items: flex-end;
        justify-content: space-between;
        gap: 24px;
        margin-bottom: 24px;
        flex-wrap: wrap;
    }

    .ep-price-header__text {
        max-width: 680px;
    }

    .ep-brand-tabs {
        display: inline-flex;
        background: #e9edf2;
        padding: 4px;
        border-radius: 10px;
        gap: 4px;
        flex-wrap: wrap;
    }

    .ep-brand-tab {
        border: none;
        background: transparent;
        color: #475569;
        font-size: 14px;
        font-weight: 600;
        padding: 9px 16px;
        border-radius: 8px;
        cursor: pointer;
        transition: all 0.2s ease;

        &:hover {
            color: #1a1f25;
        }

        &.is-active {
            background: #ffffff;
            color: #1a1f25;
            box-shadow: 0 2px 8px rgba(15, 23, 42, 0.08);
        }

        &--weichai.is-active {
            background: $ep-orange;
            color: #ffffff;
        }

        &--mwm.is-active {
            background: $ep-dark;
            color: #ffffff;
        }
    }

    .ep-price-card {
        background: #ffffff;
        border: 1px solid $ep-border;
        border-radius: 14px;
        box-shadow: 0 10px 32px rgba(15, 23, 42, 0.06);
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
        font-size: 15px;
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
            font-weight: 700;
            font-size: 14.5px;
            text-align: left;
            padding: 16px 20px;
            vertical-align: middle;
            border-right: 1px solid rgba(255, 255, 255, 0.14);
            min-width: 155px;
            position: sticky;
            left: 0;
            z-index: 4;
        }

        .ep-price-table__brand-head {
            color: #ffffff;
            font-weight: 800;
            font-size: 15.5px;
            text-align: center;
            padding: 13px 16px;
            letter-spacing: 0.02em;

            &--weichai {
                background-color: $ep-orange;
                border-right: 2px solid #ffffff;
            }

            &--mwm {
                background-color: $ep-dark;
            }
        }

        .ep-price-table__sub-head {
            font-size: 13px;
            font-weight: 700;
            text-align: right;
            padding: 11px 16px;
            line-height: 1.3;
            border-bottom: 1px solid $ep-border;
            white-space: nowrap;

            span {
                display: block;
                font-size: 11.5px;
                font-weight: 500;
                opacity: 0.78;
                margin-top: 2px;
            }

            &--weichai {
                background-color: #fff4ec;
                color: #9a3412;
                border-right: 1px solid #f7dfd0;
            }

            &--mwm {
                background-color: #eef2f6;
                color: $ep-dark;
                border-right: 1px solid #dce3eb;

                &:last-child {
                    border-right: none;
                }
            }
        }

        .ep-price-table__group-end {
            border-right: 2px solid #cbd5e1 !important;
        }

        &.is-single-brand .ep-price-table__group-end {
            border-right: none !important;
        }

        tbody {
            tr {
                cursor: pointer;
                transition: background-color 0.14s ease;

                &:nth-child(even) {
                    background-color: #fafbfd;

                    th.ep-price-table__power-cell {
                        background-color: #fafbfd;
                    }
                }

                &:hover {
                    background-color: #fff6ef;

                    th.ep-price-table__power-cell {
                        background-color: #fff6ef;
                    }
                }

                &.is-selected {
                    background-color: #ffefe2;

                    th.ep-price-table__power-cell {
                        background-color: #ffefe2;
                    }

                    .ep-power-pill {
                        background-color: $ep-orange;
                        color: #ffffff;
                        border-color: $ep-orange;

                        small {
                            color: rgba(255, 255, 255, 0.9);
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
                padding: 13px 20px;
                border-bottom: 1px solid #edf0f5;
                border-right: 1px solid $ep-border;
                text-align: left;
                vertical-align: middle;
                white-space: nowrap;
            }

            td.ep-price-table__num {
                padding: 13px 16px;
                text-align: right;
                vertical-align: middle;
                border-bottom: 1px solid #edf0f5;
                border-right: 1px solid #f1f4f8;
                color: #334155;
                font-weight: 500;
                white-space: nowrap;

                &:last-child {
                    border-right: none;
                }

                &--primary {
                    font-weight: 700;
                    color: #111827;
                }
            }
        }
    }

    .ep-power-pill {
        display: inline-flex;
        align-items: baseline;
        gap: 5px;
        font-weight: 800;
        font-size: 15px;
        color: $ep-dark;
        background-color: #f1f5f9;
        border: 1px solid #dde4ee;
        padding: 5px 12px;
        border-radius: 8px;
        transition: all 0.16s ease;

        small {
            font-size: 12px;
            font-weight: 600;
            color: #64748b;
        }
    }

    .ep-price-footer {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 20px;
        padding: 18px 24px;
        background: #f8fafc;
        border-top: 1px solid $ep-border;
        flex-wrap: wrap;

        @media (max-width: 640px) {
            padding: 16px;
        }
    }

    .ep-price-footer__hint {
        margin: 0;
        font-size: 14.5px;
        color: #475569;
    }

    .ep-selected-badge {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        font-size: 15px;
        color: #1e293b;
        background: #fff3e8;
        border: 1px solid #fed7aa;
        padding: 7px 14px;
        border-radius: 8px;

        strong {
            color: $ep-orange;
            font-weight: 800;
        }
    }

    /* ===== 6. SPLIT INDEPENDENT ENERGY ===== */
    .ep-split {
        display: grid;
        grid-template-columns: 1.35fr 0.95fr;
        gap: 44px;
        align-items: start;

        @media (max-width: 900px) {
            grid-template-columns: 1fr;
            gap: 28px;
        }
    }

    .ep-split__text p {
        font-size: 16px;
        color: #374151;
        margin: 0 0 18px;
        line-height: 1.7;

        &:last-child {
            margin-bottom: 0;
        }
    }

    .ep-energy-card {
        background-color: $ep-dark;
        color: #ffffff;
        border-radius: 14px;
        padding: 28px 30px;
        box-shadow: 0 12px 28px rgba(30, 43, 55, 0.16);
    }

    .ep-energy-card__heading {
        font-size: 15px;
        font-weight: 800;
        letter-spacing: 0.05em;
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
                font-size: 16px;
                font-weight: 700;
                color: #ffffff;
                line-height: 1.3;
                margin-bottom: 2px;
            }

            span {
                display: block;
                font-size: 13.5px;
                color: #9fb0c2;
            }
        }
    }

    /* ===== 8. EFFICIENCY PROSE ===== */
    .ep-prose {
        max-width: 980px;

        p {
            font-size: 16px;
            color: #374151;
            line-height: 1.72;
            margin: 0 0 16px;

            &:last-child {
                margin-bottom: 0;
            }
        }
    }

    /* ===== 9. DESIGN SCOPE LIST ===== */
    .ep-design-lead {
        font-size: 16.5px;
        font-weight: 700;
        color: #1a1f25;
        margin: 0 0 18px;
    }

    .ep-bullet-list {
        list-style: none;
        padding: 0;
        margin: 0;
        display: flex;
        flex-direction: column;
        gap: 12px;
        max-width: 980px;

        li {
            position: relative;
            padding-left: 22px;
            font-size: 15.5px;
            color: #2c3440;
            line-height: 1.58;

            &::before {
                content: '';
                position: absolute;
                left: 0;
                top: 9px;
                width: 8px;
                height: 8px;
                border-radius: 50%;
                background-color: $ep-orange;
            }
        }
    }

    /* ===== 10. 12-STEP WORK ALGORITHM ===== */
    .ep-algo-grid {
        list-style: none;
        margin: 0;
        padding: 0;
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 20px;

        @media (max-width: 1024px) {
            grid-template-columns: repeat(3, 1fr);
        }

        @media (max-width: 720px) {
            grid-template-columns: repeat(2, 1fr);
            gap: 14px;
        }

        @media (max-width: 460px) {
            grid-template-columns: 1fr;
        }
    }

    .ep-algo-card {
        position: relative;
        background: #ffffff;
        border: 1px solid #ebeff4;
        border-radius: 12px;
        padding: 26px 18px;
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
        min-height: 136px;
        box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);
        transition: transform 0.2s ease, box-shadow 0.2s ease;

        &:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 24px rgba(15, 23, 42, 0.08);
        }

        &.has-arrow::after {
            content: '›';
            position: absolute;
            right: -15px;
            top: 44px;
            color: $ep-orange;
            font-size: 24px;
            font-weight: 700;
            line-height: 1;
            pointer-events: none;

            @media (max-width: 1024px) {
                display: none;
            }
        }
    }

    .ep-algo-card__num {
        width: 36px;
        height: 36px;
        border-radius: 50%;
        background-color: $ep-orange;
        color: #ffffff;
        font-size: 14px;
        font-weight: 700;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-bottom: 14px;
        flex-shrink: 0;
    }

    .ep-algo-card__title {
        font-size: 15px;
        font-weight: 700;
        color: #1a1f25;
        line-height: 1.38;
    }

    /* ===== 11. BOTTOM DARK CTA BANNER ===== */
    .ep-cta-banner {
        background-color: $ep-dark;
        color: #ffffff;
        padding: 46px 0;
    }

    .ep-cta-banner__inner {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 24px;
        flex-wrap: wrap;
    }

    .ep-cta-banner__title {
        font-size: 28px;
        font-weight: 800;
        color: #ffffff;
        margin: 0 0 8px;
        line-height: 1.2;

        @media (max-width: 640px) {
            font-size: 23px;
        }
    }

    .ep-cta-banner__contacts {
        display: flex;
        align-items: center;
        gap: 10px;
        flex-wrap: wrap;
        font-size: 16px;
        color: #b4c2d1;
    }

    .ep-cta-banner__link {
        color: #d6e0ea;
        text-decoration: none;
        transition: color 0.15s ease;

        &:hover {
            color: $ep-orange;
        }
    }

    .ep-cta-banner__dot {
        color: #64748b;
    }

    /* ===== RESPONSIVE STACKED CARDS FOR TABLES ===== */
    @media (max-width: 720px) {
        .ep-table-wrapper--selection {
            border: none;
            box-shadow: none;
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
                border: 1px solid $ep-border;
                border-radius: 10px;
                overflow: hidden;
                background: #ffffff;
                box-shadow: 0 3px 12px rgba(15, 23, 42, 0.05);
            }

            tbody th.ep-selection-table__task {
                width: 100%;
                background: $ep-orange;
                color: #ffffff;
                padding: 12px 14px;
                border-right: none;
                border-bottom: none;
            }

            tbody td {
                padding: 10px 14px;
                border-right: none;
                border-bottom: 1px solid #eef1f5;

                &::before {
                    content: attr(data-label);
                    display: block;
                    font-size: 11.5px;
                    font-weight: 700;
                    text-transform: uppercase;
                    letter-spacing: 0.03em;
                    color: #64748b;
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
                border: 1px solid $ep-border;
                border-radius: 10px;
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
                    border-color: rgba(255, 255, 255, 0.2);
                    color: #ffffff;

                    small {
                        color: #cbd5e1;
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
                    font-size: 13px;
                    font-weight: 500;
                    color: #64748b;
                    text-align: left;
                }
            }
        }
    }
</style>
