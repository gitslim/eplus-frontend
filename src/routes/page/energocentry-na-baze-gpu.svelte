<script context="module">
    import SvelteSeo from 'svelte-seo'
</script>

<script>
    import { t } from 'svelte-i18n'
    import { session } from '$app/stores'
    import Modal from '$lib/components/Modal.svelte'
    import ContactForm from '$lib/components/ContactForm.svelte'

    $: currentLocale = $session?.locale || 'ru'
    $: p = currentLocale === 'en' ? '/en' : ''

    let proposalSubmitted = false

    function reachGoal() {
        if (typeof window !== 'undefined' && typeof window.ym === 'function') {
            window.ym(54841009, 'reachGoal', 'lidformsiteyagtm')
        }
    }

    function formatNum(num, loc) {
        const fixed = num.toFixed(2)
        if (loc === 'en') {
            const [intPart, decPart] = fixed.split('.')
            const spaced = intPart.replace(/\B(?=(\d{3})+(?!\d))/g, ',')
            return `${spaced}.${decPart}`
        }
        const [intPart, decPart] = fixed.split('.')
        const spaced = intPart.replace(/\B(?=(\d{3})+(?!\d))/g, '\u00A0')
        return `${spaced},${decPart}`
    }

    $: applicationCards = [
        { num: '01', title: $t('gpu_offer_page.s2_app_1') },
        { num: '02', title: $t('gpu_offer_page.s2_app_2') },
        { num: '03', title: $t('gpu_offer_page.s2_app_3') },
        { num: '04', title: $t('gpu_offer_page.s2_app_4') }
    ]

    $: kpiCards = [
        { label: $t('gpu_offer_page.s2_kpi_1_label'), value: $t('gpu_offer_page.s2_kpi_1_val') },
        { label: $t('gpu_offer_page.s2_kpi_2_label'), value: $t('gpu_offer_page.s2_kpi_2_val') },
        { label: $t('gpu_offer_page.s2_kpi_3_label'), value: $t('gpu_offer_page.s2_kpi_3_val') }
    ]

    $: turnkeyStages = [
        { num: '01', tone: 'peach', title: $t('gpu_offer_page.s3_stage_1_title'), text: $t('gpu_offer_page.s3_stage_1_text') },
        { num: '02', tone: 'gray',  title: $t('gpu_offer_page.s3_stage_2_title'), text: $t('gpu_offer_page.s3_stage_2_text') },
        { num: '03', tone: 'peach', title: $t('gpu_offer_page.s3_stage_3_title'), text: $t('gpu_offer_page.s3_stage_3_text') },
        { num: '04', tone: 'gray',  title: $t('gpu_offer_page.s3_stage_4_title'), text: $t('gpu_offer_page.s3_stage_4_text') },
        { num: '05', tone: 'peach', title: $t('gpu_offer_page.s3_stage_5_title'), text: $t('gpu_offer_page.s3_stage_5_text') },
        { num: '06', tone: 'gray',  title: $t('gpu_offer_page.s3_stage_6_title'), text: $t('gpu_offer_page.s3_stage_6_text') }
    ]

    $: economicRows = [
        { region: $t('gpu_offer_page.s4_region_1'),  gpu: 4.00, grid: 8.77,  savings: 4.77 },
        { region: $t('gpu_offer_page.s4_region_2'),  gpu: 4.11, grid: 10.42, savings: 6.31 },
        { region: $t('gpu_offer_page.s4_region_3'),  gpu: 4.20, grid: 9.61,  savings: 5.41 },
        { region: $t('gpu_offer_page.s4_region_4'),  gpu: 4.18, grid: 10.25, savings: 6.07 },
        { region: $t('gpu_offer_page.s4_region_5'),  gpu: 4.08, grid: 10.49, savings: 6.41 },
        { region: $t('gpu_offer_page.s4_region_6'),  gpu: 4.04, grid: 10.60, savings: 6.56 },
        { region: $t('gpu_offer_page.s4_region_7'),  gpu: 4.10, grid: 8.93,  savings: 4.83 },
        { region: $t('gpu_offer_page.s4_region_8'),  gpu: 3.81, grid: 8.44,  savings: 4.63 },
        { region: $t('gpu_offer_page.s4_region_9'),  gpu: 3.07, grid: 10.05, savings: 6.98 },
        { region: $t('gpu_offer_page.s4_region_10'), gpu: 3.34, grid: 10.05, savings: 6.71 }
    ]

    const priceRows = [
        { mw: 1,  wSupply: 47.93,  wProject: 2.40,  wMount: 1.80,  mSupply: 58.50,   mProject: 2.93,  mMount: 1.25  },
        { mw: 5,  wSupply: 239.64, wProject: 11.98, wMount: 9.00,  mSupply: 292.50,  mProject: 14.63, mMount: 6.25  },
        { mw: 10, wSupply: 479.28, wProject: 23.96, wMount: 18.00, mSupply: 585.00,  mProject: 29.25, mMount: 12.50 },
        { mw: 15, wSupply: 718.91, wProject: 35.95, wMount: 27.00, mSupply: 877.50,  mProject: 43.88, mMount: 18.75 },
        { mw: 20, wSupply: 958.55, wProject: 47.93, wMount: 36.00, mSupply: 1170.00, mProject: 58.50, mMount: 25.00 }
    ]

    $: competencies = [
        { title: $t('gpu_offer_page.s7_comp_1_title'), text: $t('gpu_offer_page.s7_comp_1_text') },
        { title: $t('gpu_offer_page.s7_comp_2_title'), text: $t('gpu_offer_page.s7_comp_2_text') },
        { title: $t('gpu_offer_page.s7_comp_3_title'), text: $t('gpu_offer_page.s7_comp_3_text') }
    ]

    $: advantages = [
        { title: $t('gpu_offer_page.s7_adv_1_title'), text: $t('gpu_offer_page.s7_adv_1_text') },
        { title: $t('gpu_offer_page.s7_adv_2_title'), text: $t('gpu_offer_page.s7_adv_2_text') },
        { title: $t('gpu_offer_page.s7_adv_3_title'), text: $t('gpu_offer_page.s7_adv_3_text') },
        { title: $t('gpu_offer_page.s7_adv_4_title'), text: $t('gpu_offer_page.s7_adv_4_text') },
        { title: $t('gpu_offer_page.s7_adv_5_title'), text: $t('gpu_offer_page.s7_adv_5_text') },
        { title: $t('gpu_offer_page.s7_adv_6_title'), text: $t('gpu_offer_page.s7_adv_6_text') }
    ]
</script>

<SvelteSeo
    title="{$t('gpu_offer_page.meta_title')}"
    description="{$t('gpu_offer_page.meta_description')}"
/>

<svelte:head>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
    <link
        href="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@400;600;700;800&display=swap"
        rel="stylesheet"
    />
    <meta property="og:type" content="article" />
    <meta property="og:title" content="{$t('gpu_offer_page.meta_title')}" />
    <meta property="og:description" content="{$t('gpu_offer_page.meta_description')}" />
    <meta property="og:url" content="https://xn--c1adkmgpem4hrai.xn--p1ai/page/energocentry-na-baze-gpu" />
    <meta property="og:image" content="https://xn--c1adkmgpem4hrai.xn--p1ai/images/energocentry-gpu/hero-bg.jpg" />
</svelte:head>

<main class="gpu-page">
    <!-- ==================== SLIDE 1: HERO ==================== -->
    <section class="gpu-hero" aria-labelledby="gpu-hero-heading">
        <div class="gpu-hero__frame">
            <img
                src="/images/energocentry-gpu/hero-bg.jpg"
                alt="{$t('gpu_offer_page.hero_img_alt')}"
                class="gpu-hero__img"
                width="1491"
                height="1055"
                fetchpriority="high"
            />
            <div class="gpu-hero__content">
                <h1 id="gpu-hero-heading" class="gpu-hero__title">
                    <span>{$t('gpu_offer_page.hero_line_1')}</span>
                    <span>{$t('gpu_offer_page.hero_line_2')}</span>
                    <span>{$t('gpu_offer_page.hero_line_3')}</span>
                </h1>
                <span class="gpu-hero__rule" aria-hidden="true"></span>
            </div>
        </div>
    </section>

    <!-- ==================== SLIDE 2: OVERVIEW & ECONOMIC KPIs ==================== -->
    <section class="gpu-slide gpu-slide--white" aria-labelledby="gpu-s2-heading">
        <div class="gpu-container">
            <p class="gpu-eyebrow">{$t('gpu_offer_page.s2_eyebrow')}</p>
            <h2 id="gpu-s2-heading" class="gpu-h2">{$t('gpu_offer_page.s2_title')}</h2>
            <p class="gpu-lead-navy">{$t('gpu_offer_page.s2_lead')}</p>

            <div class="gpu-apps-grid">
                {#each applicationCards as card}
                    <div class="gpu-app-card">
                        <span class="gpu-app-card__num">{card.num}</span>
                        <span class="gpu-app-card__title">{card.title}</span>
                    </div>
                {/each}
            </div>

            <div class="gpu-navy-banner">
                <p class="gpu-navy-banner__text">{$t('gpu_offer_page.s2_banner_text')}</p>
                <div class="gpu-navy-banner__stat">
                    <span class="gpu-navy-banner__num">{$t('gpu_offer_page.s2_banner_stat')}</span>
                    <span class="gpu-navy-banner__sub">{$t('gpu_offer_page.s2_banner_stat_sub')}</span>
                </div>
            </div>

            <h3 class="gpu-h3">{$t('gpu_offer_page.s2_econ_title')}</h3>
            <div class="gpu-kpi-grid">
                {#each kpiCards as kpi}
                    <div class="gpu-kpi-card">
                        <div class="gpu-kpi-card__head">{kpi.label}</div>
                        <div class="gpu-kpi-card__val">{kpi.value}</div>
                    </div>
                {/each}
            </div>
        </div>
    </section>

    <!-- ==================== SLIDE 3: GAS PISTON UNITS & TURNKEY STAGES ==================== -->
    <section class="gpu-slide gpu-slide--white gpu-slide--bordered" aria-labelledby="gpu-s3-heading">
        <div class="gpu-container">
            <p class="gpu-eyebrow">{$t('gpu_offer_page.s3_eyebrow')}</p>
            <h2 id="gpu-s3-heading" class="gpu-h2">{$t('gpu_offer_page.s3_title')}</h2>

            <div class="gpu-intro-split">
                <p class="gpu-intro-split__text">{$t('gpu_offer_page.s3_desc')}</p>
                <figure class="gpu-intro-split__figure">
                    <img
                        src="/images/energocentry-gpu/gpu-modular.jpg"
                        alt="{$t('gpu_offer_page.s3_img_alt')}"
                        width="835"
                        height="391"
                        loading="lazy"
                    />
                    <figcaption>{$t('gpu_offer_page.s3_img_caption')}</figcaption>
                </figure>
            </div>

            <h3 class="gpu-h3 gpu-h3--stages">{$t('gpu_offer_page.s3_stages_title')}</h3>
            <div class="gpu-stages-grid">
                {#each turnkeyStages as stage}
                    <article
                        class="gpu-stage-card"
                        class:gpu-stage-card--peach={stage.tone === 'peach'}
                        class:gpu-stage-card--gray={stage.tone === 'gray'}
                    >
                        <span class="gpu-stage-card__num">{stage.num}</span>
                        <h4 class="gpu-stage-card__title">{stage.title}</h4>
                        <p class="gpu-stage-card__text">{stage.text}</p>
                    </article>
                {/each}
            </div>
        </div>
    </section>

    <!-- ==================== SLIDE 4: REGIONAL ECONOMIC COMPARISON ==================== -->
    <section class="gpu-slide gpu-slide--white gpu-slide--bordered" aria-labelledby="gpu-s4-heading">
        <div class="gpu-container">
            <p class="gpu-eyebrow">{$t('gpu_offer_page.s4_eyebrow')}</p>
            <h2 id="gpu-s4-heading" class="gpu-h2 gpu-h2--compact gpu-h2--long">{$t('gpu_offer_page.s4_title')}</h2>
            <p class="gpu-subtitle">{$t('gpu_offer_page.s4_subtitle')}</p>

            <div
                tabindex="0"
                role="region"
                aria-labelledby="gpu-s4-heading"
                class="gpu-table-wrap gpu-table-wrap--econ"
            >
                <table class="gpu-econ-table">
                    <thead>
                        <tr>
                            <th scope="col" class="gpu-econ-table__th-region">
                                {$t('gpu_offer_page.s4_col_region')}
                            </th>
                            <th scope="col" class="gpu-econ-table__th-num">
                                <span>{$t('gpu_offer_page.s4_col_gpu_top')}</span>
                                <span class="gpu-th-unit">{$t('gpu_offer_page.s4_col_unit')}</span>
                            </th>
                            <th scope="col" class="gpu-econ-table__th-num">
                                <span>{$t('gpu_offer_page.s4_col_grid_top')}</span>
                                <span class="gpu-th-unit">{$t('gpu_offer_page.s4_col_unit')}</span>
                            </th>
                            <th scope="col" class="gpu-econ-table__th-num">
                                <span>{$t('gpu_offer_page.s4_col_savings_top')}</span>
                                <span class="gpu-th-unit">{$t('gpu_offer_page.s4_col_unit')}</span>
                            </th>
                        </tr>
                    </thead>
                    <tbody>
                        {#each economicRows as row}
                            <tr>
                                <th scope="row" class="gpu-econ-table__region">{row.region}</th>
                                <td
                                    class="gpu-econ-table__val"
                                    data-label="{$t('gpu_offer_page.s4_col_gpu_top')}, {$t('gpu_offer_page.s4_col_unit')}"
                                >
                                    {formatNum(row.gpu, currentLocale)}
                                </td>
                                <td
                                    class="gpu-econ-table__val"
                                    data-label="{$t('gpu_offer_page.s4_col_grid_top')}, {$t('gpu_offer_page.s4_col_unit')}"
                                >
                                    {formatNum(row.grid, currentLocale)}
                                </td>
                                <td
                                    class="gpu-econ-table__val gpu-econ-table__val--savings"
                                    data-label="{$t('gpu_offer_page.s4_col_savings_top')}, {$t('gpu_offer_page.s4_col_unit')}"
                                >
                                    {formatNum(row.savings, currentLocale)}
                                </td>
                            </tr>
                        {/each}
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <!-- ==================== SLIDE 5: GPU SUPPLY PRICE LIST ==================== -->
    <section class="gpu-slide gpu-slide--white gpu-slide--bordered" aria-labelledby="gpu-s5-heading">
        <div class="gpu-container">
            <p class="gpu-eyebrow">{$t('gpu_offer_page.s5_eyebrow')}</p>
            <h2 id="gpu-s5-heading" class="gpu-h2 gpu-h2--compact">{$t('gpu_offer_page.s5_title')}</h2>
            <p class="gpu-subtitle">{$t('gpu_offer_page.s5_subtitle')}</p>

            <p class="gpu-scroll-hint" aria-hidden="true">{$t('gpu_offer_page.s5_scroll_hint')}</p>

            <div
                tabindex="0"
                role="region"
                aria-labelledby="gpu-s5-heading"
                class="gpu-table-wrap gpu-table-wrap--price"
            >
                <table class="gpu-price-table">
                    <colgroup>
                        <col class="gpu-price-col-mw" />
                        <col class="gpu-price-col-data" />
                        <col class="gpu-price-col-data" />
                        <col class="gpu-price-col-data" />
                        <col class="gpu-price-col-data" />
                        <col class="gpu-price-col-data" />
                        <col class="gpu-price-col-data" />
                    </colgroup>
                    <thead>
                        <tr class="gpu-price-table__group-row">
                            <th scope="col" class="gpu-price-table__th-power-top">
                                {$t('gpu_offer_page.s5_col_power')}
                            </th>
                            <th scope="colgroup" colspan="3" class="gpu-price-table__th-weichai">
                                Weichai
                            </th>
                            <th scope="colgroup" colspan="3" class="gpu-price-table__th-mwm">
                                MWM
                            </th>
                        </tr>
                        <tr class="gpu-price-table__sub-row">
                            <th scope="col" class="gpu-price-table__th-power-sub">
                                {$t('gpu_offer_page.s5_col_mw')}
                            </th>
                            <th scope="col">{$t('gpu_offer_page.s5_col_supply')}</th>
                            <th scope="col">{$t('gpu_offer_page.s5_col_project')}</th>
                            <th scope="col">{$t('gpu_offer_page.s5_col_mount')}</th>
                            <th scope="col">{$t('gpu_offer_page.s5_col_supply')}</th>
                            <th scope="col">{$t('gpu_offer_page.s5_col_project')}</th>
                            <th scope="col">{$t('gpu_offer_page.s5_col_mount')}</th>
                        </tr>
                    </thead>
                    <tbody>
                        {#each priceRows as row}
                            <tr>
                                <th scope="row" class="gpu-price-table__mw">{row.mw}</th>
                                <td class="gpu-price-table__num gpu-price-table__num--orange">
                                    {formatNum(row.wSupply, currentLocale)}
                                </td>
                                <td class="gpu-price-table__num">{formatNum(row.wProject, currentLocale)}</td>
                                <td class="gpu-price-table__num">{formatNum(row.wMount, currentLocale)}</td>
                                <td class="gpu-price-table__num gpu-price-table__num--bold">
                                    {formatNum(row.mSupply, currentLocale)}
                                </td>
                                <td class="gpu-price-table__num">{formatNum(row.mProject, currentLocale)}</td>
                                <td class="gpu-price-table__num">{formatNum(row.mMount, currentLocale)}</td>
                            </tr>
                        {/each}
                    </tbody>
                </table>
            </div>

            <p class="gpu-footnote">{$t('gpu_offer_page.s5_note')}</p>
        </div>
    </section>

    <!-- ==================== SLIDE 6: PROJECT FINANCING MODELS ==================== -->
    <section class="gpu-slide gpu-slide--white gpu-slide--bordered" aria-labelledby="gpu-s6-heading">
        <div class="gpu-container">
            <p class="gpu-eyebrow">{$t('gpu_offer_page.s6_eyebrow')}</p>
            <h2 id="gpu-s6-heading" class="gpu-h2">{$t('gpu_offer_page.s6_title')}</h2>

            <div class="gpu-finance-grid">
                <article class="gpu-finance-card">
                    <header class="gpu-finance-card__head">
                        <span class="gpu-finance-card__num">01</span>
                        <h3 class="gpu-finance-card__title">{$t('gpu_offer_page.s6_m1_title')}</h3>
                        <p class="gpu-finance-card__sub">{$t('gpu_offer_page.s6_m1_sub')}</p>
                    </header>
                    <div class="gpu-finance-card__band gpu-finance-card__band--gray">
                        <h4>{$t('gpu_offer_page.s6_label_finance')}</h4>
                        <p>{$t('gpu_offer_page.s6_m1_finance')}</p>
                    </div>
                    <div class="gpu-finance-card__band gpu-finance-card__band--white">
                        <h4>{$t('gpu_offer_page.s6_label_impl')}</h4>
                        <p>{$t('gpu_offer_page.s6_m1_impl')}</p>
                    </div>
                    <div class="gpu-finance-card__band gpu-finance-card__band--gray">
                        <h4>{$t('gpu_offer_page.s6_label_handover')}</h4>
                        <p>{$t('gpu_offer_page.s6_m1_handover')}</p>
                    </div>
                    <footer class="gpu-finance-card__foot">
                        {$t('gpu_offer_page.s6_m1_footer')}
                    </footer>
                </article>

                <article class="gpu-finance-card">
                    <header class="gpu-finance-card__head">
                        <span class="gpu-finance-card__num">02</span>
                        <h3 class="gpu-finance-card__title">{$t('gpu_offer_page.s6_m2_title')}</h3>
                        <p class="gpu-finance-card__sub">{$t('gpu_offer_page.s6_m2_sub')}</p>
                    </header>
                    <div class="gpu-finance-card__band gpu-finance-card__band--gray">
                        <h4>{$t('gpu_offer_page.s6_label_finance')}</h4>
                        <p>{$t('gpu_offer_page.s6_m2_finance')}</p>
                    </div>
                    <div class="gpu-finance-card__band gpu-finance-card__band--white">
                        <h4>{$t('gpu_offer_page.s6_label_impl')}</h4>
                        <p>{$t('gpu_offer_page.s6_m2_impl')}</p>
                    </div>
                    <div class="gpu-finance-card__band gpu-finance-card__band--gray">
                        <h4>{$t('gpu_offer_page.s6_label_handover')}</h4>
                        <p>{$t('gpu_offer_page.s6_m2_handover')}</p>
                    </div>
                    <footer class="gpu-finance-card__foot">
                        {$t('gpu_offer_page.s6_m2_footer')}
                    </footer>
                </article>
            </div>

            <div class="gpu-orange-divider" aria-hidden="true"></div>
            <p class="gpu-footnote gpu-footnote--sm">{$t('gpu_offer_page.s6_note')}</p>
        </div>
    </section>

    <!-- ==================== SLIDE 7: ABOUT ENERGY PLUS ==================== -->
    <section class="gpu-slide gpu-slide--white gpu-slide--bordered" aria-labelledby="gpu-s7-heading">
        <div class="gpu-container">
            <p class="gpu-eyebrow">{$t('gpu_offer_page.s7_eyebrow')}</p>
            <h2 id="gpu-s7-heading" class="gpu-h2 gpu-h2--compact">{$t('gpu_offer_page.s7_title')}</h2>
            <p class="gpu-subtitle gpu-subtitle--wide">{$t('gpu_offer_page.s7_lead')}</p>

            <div class="gpu-stats-grid">
                <div class="gpu-stat-box">
                    <span class="gpu-stat-box__val">{$t('gpu_offer_page.s7_stat_1_val')}</span>
                    <span class="gpu-stat-box__label">{$t('gpu_offer_page.s7_stat_1_label')}</span>
                </div>
                <div class="gpu-stat-box">
                    <span class="gpu-stat-box__val">{$t('gpu_offer_page.s7_stat_2_val')}</span>
                    <span class="gpu-stat-box__label">{$t('gpu_offer_page.s7_stat_2_label')}</span>
                </div>
            </div>

            <div class="gpu-about-columns">
                <div class="gpu-comp-col">
                    <h3 class="gpu-h3">{$t('gpu_offer_page.s7_comp_heading')}</h3>
                    <div class="gpu-comp-list">
                        {#each competencies as item}
                            <div class="gpu-comp-item">
                                <h4>{item.title}</h4>
                                <p>{item.text}</p>
                            </div>
                        {/each}
                    </div>
                </div>

                <div class="gpu-adv-col">
                    <h3 class="gpu-h3">{$t('gpu_offer_page.s7_adv_heading')}</h3>
                    <div class="gpu-adv-grid">
                        {#each advantages as adv}
                            <div class="gpu-adv-card">
                                <h4>{adv.title}</h4>
                                <p>{adv.text}</p>
                            </div>
                        {/each}
                    </div>
                </div>
            </div>

            <div class="gpu-responsibility-banner">
                <h3>{$t('gpu_offer_page.s7_banner_title')}</h3>
                <p>{$t('gpu_offer_page.s7_banner_text')}</p>
            </div>
        </div>
    </section>

    <!-- ==================== SLIDE 8: SITE PLAN, CLOSING CTA & CONTACTS ==================== -->
    <section class="gpu-closing" aria-label="{$t('gpu_offer_page.s8_logo_alt')}">
        <div class="gpu-container gpu-closing__body">
            <div class="gpu-closing__brand">
                <img
                    src="/images/energocentry-gpu/logo-presentation.png"
                    alt="{$t('gpu_offer_page.s8_logo_alt')}"
                    class="gpu-closing__logo"
                    width="680"
                    height="139"
                    loading="lazy"
                />
                <div class="gpu-closing__rule" aria-hidden="true"></div>
            </div>

            <figure class="gpu-closing__visual">
                <img
                    src="/images/energocentry-gpu/site-plan.jpg"
                    alt="{$t('gpu_offer_page.s8_plan_alt')}"
                    width="1280"
                    height="800"
                    loading="lazy"
                />
            </figure>

            <div class="gpu-closing__copy">
                <p>{$t('gpu_offer_page.s8_p1')}</p>
                <p>{$t('gpu_offer_page.s8_p2')}</p>
            </div>

            <div class="gpu-closing__cta">
                <Modal>
                    <div slot="trigger" let:open>
                        <button
                            type="button"
                            class="gpu-cta-btn"
                            on:click={() => { proposalSubmitted = false; open(); }}
                        >
                            {$t('gpu_offer_page.s8_cta_btn')}
                        </button>
                    </div>
                    <div slot="content" class="modal-content" let:store={{ close }}>
                        <div class="box">
                            {#if proposalSubmitted}
                                <div class="notification is-light is-success">
                                    <button type="button" class="delete" on:click={close}></button>
                                    {$t('form.request_accepted')}
                                </div>
                            {:else}
                                <h3 class="title is-4 mb-4">{$t('gpu_offer_page.s8_modal_title')}</h3>
                                <ContactForm
                                    lead={{
                                        title: 'Спецпредложение: Энергоцентры на базе ГПУ',
                                        comments: 'Запрос коммерческого предложения со страницы «Энергоцентры на базе ГПУ»'
                                    }}
                                    on:success={() => { reachGoal(); proposalSubmitted = true; }}
                                />
                            {/if}
                        </div>
                    </div>
                </Modal>
            </div>
        </div>

        <div class="gpu-closing__bar">
            <div class="gpu-container gpu-closing__bar-inner">
                <div class="gpu-closing__contacts">
                    <a rel="external" href="tel:+74957907697" class="gpu-closing__link callibri_phone zphone">
                        +7 (495) 790-76-97
                    </a>
                    <span class="gpu-closing__sep" aria-hidden="true">|</span>
                    <a href="mailto:info@energy-plus.biz" class="gpu-closing__link">
                        info@energy-plus.biz
                    </a>
                    <span class="gpu-closing__sep" aria-hidden="true">|</span>
                    <a href="{p}/" class="gpu-closing__link">
                        {$t('gpu_offer_page.s8_site_label')}
                    </a>
                </div>
                <p class="gpu-closing__address">{$t('gpu_offer_page.s8_address')}</p>
            </div>
        </div>
    </section>
</main>

<style lang="scss">
    /* Exact color palette extracted from presentation PDF */
    $navy: #14274c;
    $navy-table: #122143;
    $navy-price: #142344;
    $navy-finance: #112147;
    $navy-about: #142247;
    $navy-bar: #20284e;
    $navy-copy: #20284d;

    $orange: #d84e08;
    $orange-vivid: #d94a00;
    $orange-deep: #c84410;
    $orange-finance: #c7450e;
    $orange-rule: #d45d28;
    $orange-light: #ff9a4d;
    $orange-num: #ffa65c;

    $peach: #fdeddd;
    $peach-stage: #fcebd9;
    $peach-foot: #fff0e0;
    $peach-adv: #fff1e3;

    $gray-card: #f1f4f7;
    $gray-stage: #f1f3f5;
    $gray-row: #f0f2f4;
    $gray-price-row: #edf0f2;
    $gray-finance: #f0f3f5;
    $gray-closing: #e8ebf2;

    $slate: #4c6580;
    $slate-muted: #50677f;
    $border-slide: #e4eaf1;

    .gpu-page {
        font-family: 'Noto Sans', 'DejaVu Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        color: $navy;
        background-color: #ffffff;
        line-height: 1.5;
        -webkit-font-smoothing: antialiased;
    }

    .gpu-container {
        inline-size: 100%;
        padding-inline: 4.5rem;

        @media (max-width: 1024px) {
            padding-inline: 3rem;
        }

        @media (max-width: 768px) {
            padding-inline: 1rem;
        }
    }

    .gpu-slide {
        padding-block: clamp(3.25rem, 5vw, 5rem);

        &--white {
            background-color: #ffffff;
        }

        &--bordered {
            border-block-start: 1px solid $border-slide;
        }
    }

    /* Shared typography matching presentation slides */
    .gpu-eyebrow {
        font-size: clamp(0.78rem, 0.95vw, 0.95rem);
        font-weight: 700;
        color: $orange;
        letter-spacing: 0.03em;
        text-transform: uppercase;
        margin: 0 0 0.75rem;
        line-height: 1.3;
    }

    .gpu-h2 {
        font-size: clamp(1.75rem, 3.1vw, 2.85rem);
        font-weight: 800;
        color: $navy;
        line-height: 1.18;
        letter-spacing: -0.015em;
        margin: 0 0 1.25rem;
        text-transform: none;

        &--compact {
            margin-block-end: 0.55rem;
        }

        &--long {
            font-size: clamp(1.45rem, 2.55vw, 2.55rem);
        }
    }

    .gpu-h3 {
        font-size: clamp(1.25rem, 1.85vw, 1.7rem);
        font-weight: 700;
        color: $navy;
        line-height: 1.25;
        margin: 0 0 1.2rem;
        text-transform: none;

        &--stages {
            margin-block-start: 2.5rem;
        }
    }

    .gpu-lead-navy {
        font-size: clamp(1.05rem, 1.55vw, 1.48rem);
        font-weight: 400;
        color: $navy;
        line-height: 1.48;
        margin: 0 0 2.15rem;
        max-inline-size: 1200px;
    }

    .gpu-subtitle {
        font-size: clamp(0.95rem, 1.2vw, 1.18rem);
        color: $slate-muted;
        line-height: 1.5;
        margin: 0 0 1.85rem;

        &--wide {
            max-inline-size: 1200px;
            font-size: clamp(1rem, 1.3vw, 1.26rem);
            margin-block-end: 1.85rem;
        }
    }

    .gpu-footnote {
        font-size: clamp(0.875rem, 1.05vw, 1.05rem);
        color: $slate-muted;
        margin: 1.35rem 0 0;
        line-height: 1.5;

        &--sm {
            margin-block-start: 0.8rem;
            font-size: clamp(0.84rem, 0.98vw, 0.98rem);
        }
    }

    /* ==================== SLIDE 1: HERO (Full-bleed 100% width) ==================== */
    .gpu-hero {
        inline-size: 100%;
        background-color: #f5f8fc;
        border-block-end: 1px solid $border-slide;
    }

    .gpu-hero__frame {
        position: relative;
        inline-size: 100%;
        block-size: clamp(540px, 52vw, 880px);
        overflow: clip;
        background-color: #f5f8fc;

        @media (max-width: 768px) {
            block-size: auto;
            display: flex;
            flex-direction: column;
        }
    }

    .gpu-hero__img {
        display: block;
        inline-size: 100%;
        block-size: 100%;
        object-fit: cover;
        object-position: center 68%;

        @media (min-width: 1650px) {
            object-position: center 62%;
        }

        @media (max-width: 768px) {
            order: 2;
            aspect-ratio: 1491 / 1055;
            block-size: auto;
            object-position: center center;
        }
    }

    .gpu-hero__content {
        position: absolute;
        inset-block-start: clamp(2rem, 11%, 6.5rem);
        inset-inline-start: 4.5rem;
        z-index: 2;
        max-inline-size: 40%;

        @media (max-width: 1024px) {
            inset-inline-start: 3rem;
            max-inline-size: 44%;
        }

        @media (max-width: 768px) {
            position: static;
            order: 1;
            max-inline-size: 100%;
            background: linear-gradient(180deg, #ffffff 0%, #f5f8fc 100%);
            padding: 2rem 1rem 1.75rem;
        }
    }

    .gpu-hero__title {
        font-size: clamp(1.65rem, 3.2vw, 3.55rem);
        font-weight: 800;
        color: $navy;
        line-height: 1.13;
        letter-spacing: -0.015em;
        margin: 0;
        text-transform: none;

        span {
            display: block;
        }
    }

    .gpu-hero__rule {
        display: block;
        inline-size: clamp(72px, 7.5vw, 132px);
        block-size: 5px;
        background-color: $orange;
        margin-block-start: clamp(1rem, 1.8vw, 1.75rem);
    }

    /* ==================== SLIDE 2: APPLICATIONS + BANNER + KPIs ==================== */
    .gpu-apps-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 0.95rem 1.35rem;
        margin-block-end: 1.65rem;

        @media (max-width: 640px) {
            grid-template-columns: 1fr;
            gap: 0.75rem;
        }
    }

    .gpu-app-card {
        display: flex;
        align-items: center;
        gap: 1.25rem;
        background-color: $gray-card;
        border-inline-start: 5px solid $orange;
        padding: 1.35rem 1.5rem;
        min-block-size: 84px;

        @media (max-width: 640px) {
            padding: 1.1rem 1.25rem;
            min-block-size: 68px;
        }
    }

    .gpu-app-card__num {
        font-size: clamp(1.35rem, 2.2vw, 1.75rem);
        font-weight: 800;
        color: $orange;
        line-height: 1;
        flex-shrink: 0;
        font-variant-numeric: tabular-nums;
    }

    .gpu-app-card__title {
        font-size: clamp(1.1rem, 1.9vw, 1.52rem);
        font-weight: 700;
        color: $navy;
        line-height: 1.25;
    }

    .gpu-navy-banner {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 1.5rem;
        background-color: $navy;
        color: #ffffff;
        padding: clamp(1.35rem, 2.5vw, 1.85rem) clamp(1.5rem, 3vw, 2.5rem);
        margin-block-end: 2.25rem;

        @media (max-width: 640px) {
            flex-direction: column;
            align-items: flex-start;
            gap: 1rem;
        }
    }

    .gpu-navy-banner__text {
        font-size: clamp(1.2rem, 2.2vw, 2.05rem);
        font-weight: 700;
        color: #ffffff;
        line-height: 1.28;
        margin: 0;
        max-inline-size: 780px;
    }

    .gpu-navy-banner__stat {
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
        flex-shrink: 0;
        padding-inline-end: clamp(0rem, 2vw, 1.75rem);

        @media (max-width: 640px) {
            align-items: flex-start;
            text-align: start;
        }
    }

    .gpu-navy-banner__num {
        font-size: clamp(2.1rem, 3.6vw, 2.85rem);
        font-weight: 800;
        color: $orange-light;
        line-height: 1.05;
        font-variant-numeric: tabular-nums;
    }

    .gpu-navy-banner__sub {
        font-size: clamp(0.8rem, 1.05vw, 0.92rem);
        color: rgba(255, 255, 255, 0.92);
        margin-block-start: 0.25rem;
    }

    .gpu-kpi-grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 4px;

        @media (max-width: 720px) {
            grid-template-columns: 1fr;
            gap: 0.85rem;
        }
    }

    .gpu-kpi-card {
        display: flex;
        flex-direction: column;
    }

    .gpu-kpi-card__head {
        background-color: $navy;
        color: #ffffff;
        font-size: clamp(0.875rem, 1.1vw, 0.96rem);
        font-weight: 700;
        text-align: center;
        padding: 0.78rem 1rem;
        line-height: 1.3;
    }

    .gpu-kpi-card__val {
        background-color: $peach;
        color: $orange;
        font-size: clamp(1.45rem, 2.45vw, 2.05rem);
        font-weight: 800;
        text-align: center;
        padding: 1.35rem 1rem;
        line-height: 1.2;
        font-variant-numeric: tabular-nums;
        flex: 1 1 auto;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    /* ==================== SLIDE 3: GPU INTRO & TURNKEY STAGES ==================== */
    .gpu-intro-split {
        display: grid;
        grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
        gap: clamp(1.5rem, 3.5vw, 3.5rem);
        align-items: start;

        @media (max-width: 820px) {
            grid-template-columns: 1fr;
        }
    }

    .gpu-intro-split__text {
        font-size: clamp(1.02rem, 1.45vw, 1.35rem);
        color: $slate;
        line-height: 1.58;
        margin: 0;
    }

    .gpu-intro-split__figure {
        margin: 0;
        inline-size: 100%;
        max-inline-size: 680px;
        justify-self: end;

        @media (max-width: 820px) {
            max-inline-size: 100%;
            justify-self: stretch;
        }

        img {
            display: block;
            inline-size: 100%;
            block-size: auto;
            aspect-ratio: 835 / 391;
            object-fit: cover;
        }

        figcaption {
            font-size: 0.86rem;
            color: $slate;
            margin-block-start: 0.5rem;
            line-height: 1.35;
        }
    }

    .gpu-stages-grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 1.35rem;

        @media (max-width: 900px) {
            grid-template-columns: repeat(2, minmax(0, 1fr));
        }

        @media (max-width: 580px) {
            grid-template-columns: 1fr;
        }
    }

    .gpu-stage-card {
        border-radius: 10px;
        padding: 1.6rem 1.75rem 1.7rem;
        display: flex;
        flex-direction: column;

        &--peach {
            background-color: $peach-stage;
        }

        &--gray {
            background-color: $gray-stage;
        }
    }

    .gpu-stage-card__num {
        font-size: 1.5rem;
        font-weight: 800;
        color: $orange-vivid;
        line-height: 1.1;
        margin-block-end: 0.6rem;
        font-variant-numeric: tabular-nums;
    }

    .gpu-stage-card__title {
        font-size: 1.15rem;
        font-weight: 700;
        color: #141e43;
        line-height: 1.3;
        margin: 0 0 0.6rem;
    }

    .gpu-stage-card__text {
        font-size: 0.98rem;
        color: #48617c;
        line-height: 1.52;
        margin: 0;
    }

    /* ==================== TABLES WRAPPER (Modern Web Guidance responsive-table) ==================== */
    .gpu-table-wrap {
        inline-size: 100%;
        max-inline-size: 100%;
        overflow-x: auto;
        scrollbar-gutter: stable;
        overscroll-behavior-x: contain;

        &:focus-visible {
            outline: 2px solid $orange;
            outline-offset: 3px;
        }
    }

    /* ==================== SLIDE 4: REGIONAL ECONOMICS TABLE ==================== */
    .gpu-econ-table {
        inline-size: 100%;
        border-collapse: separate;
        border-spacing: 0;
        font-variant-numeric: tabular-nums;
        border-block-end: 2px solid $orange-deep;
        background-color: #ffffff;
        margin: 0;

        thead {
            position: sticky;
            inset-block-start: 0;
            z-index: 2;

            tr {
                background-color: $navy-table;
            }

            th {
                background-color: $navy-table;
                color: #ffffff;
                font-size: 0.98rem;
                font-weight: 700;
                padding: 1.05rem 1.25rem;
                line-height: 1.35;
                border: none;
                vertical-align: middle;
                text-align: start;
            }
        }

        .gpu-econ-table__th-region {
            inline-size: 38%;
        }

        .gpu-econ-table__th-num {
            inline-size: 20.66%;
            text-align: end;

            span {
                display: block;
            }
        }

        .gpu-th-unit {
            font-weight: 700;
            margin-block-start: 0.15rem;
        }

        tbody {
            tr {
                background-color: #ffffff;
                transition: background-color 0.14s ease;

                &:nth-child(even) {
                    background-color: $gray-row;
                }

                &:hover {
                    background-color: #fff6ee;
                }
            }

            th.gpu-econ-table__region {
                font-size: 1.08rem;
                font-weight: 400;
                color: $navy-table;
                padding: 0.85rem 1.25rem;
                text-align: start;
                vertical-align: middle;
                border: none;
                background: inherit;
            }

            td.gpu-econ-table__val {
                font-size: 1.08rem;
                font-weight: 400;
                color: $navy-table;
                padding: 0.85rem 1.25rem;
                text-align: end;
                vertical-align: middle;
                border: none;
                white-space: nowrap;

                &--savings {
                    font-weight: 700;
                    color: $orange-deep;
                }
            }
        }
    }

    /* Stacked responsive cards on narrow viewports */
    @media (max-width: 600px) {
        .gpu-econ-table {
            display: block;
            inline-size: 100%;
            border-block-end: none;

            thead {
                display: none;
            }

            tbody {
                display: grid;
                grid-template-columns: minmax(0, 1fr);
                gap: 0.75rem;
                inline-size: 100%;
            }

            tbody tr {
                display: block;
                inline-size: 100%;
                border: 1px solid #d9e1ea;
                border-inline-start: 4px solid $navy-table;
                background-color: #ffffff;
                padding: 0.25rem 0;
            }

            tbody tr:nth-child(even) {
                background-color: #f8fafc;
            }

            tbody th.gpu-econ-table__region {
                display: block;
                inline-size: 100%;
                font-weight: 700;
                font-size: 1.02rem;
                padding: 0.65rem 1rem 0.5rem;
                border-block-end: 1px solid #e4eaf1;
                background: transparent;
            }

            tbody td.gpu-econ-table__val {
                display: flex;
                justify-content: space-between;
                align-items: baseline;
                gap: 0.75rem;
                inline-size: 100%;
                padding: 0.5rem 1rem;
                font-size: 0.98rem;
                text-align: end;
                white-space: normal;

                &::before {
                    content: attr(data-label);
                    font-weight: 400;
                    color: $slate-muted;
                    text-align: start;
                    font-size: 0.86rem;
                }
            }
        }
    }

    /* ==================== SLIDE 5: GPU SUPPLY PRICE LIST TABLE ==================== */
    .gpu-scroll-hint {
        display: none;
        font-size: 0.82rem;
        font-weight: 600;
        color: $orange;
        margin: 0 0 0.6rem;

        @media (max-width: 720px) {
            display: block;
        }
    }

    .gpu-price-table {
        inline-size: 100%;
        min-inline-size: 680px;
        table-layout: fixed;
        border-collapse: separate;
        border-spacing: 0;
        font-variant-numeric: tabular-nums;
        border-block-end: 2px solid $orange-vivid;
        background-color: #ffffff;
        margin: 0;

        .gpu-price-col-mw {
            inline-size: 13%;
        }

        .gpu-price-col-data {
            inline-size: 14.5%;
        }

        thead {
            position: sticky;
            inset-block-start: 0;
            z-index: 3;

            th {
                color: #ffffff;
                border: none;
                text-align: center;
                vertical-align: middle;
                line-height: 1.25;
            }
        }

        .gpu-price-table__th-power-top {
            background-color: $navy-price;
            font-size: 0.95rem;
            font-weight: 700;
            padding: 0.85rem 1rem 0.35rem;
            position: sticky;
            inset-inline-start: 0;
            z-index: 4;
            min-inline-size: 112px;
        }

        .gpu-price-table__th-power-sub {
            background-color: $navy-price;
            font-size: 0.95rem;
            font-weight: 700;
            padding: 0.3rem 1rem 0.85rem;
            position: sticky;
            inset-inline-start: 0;
            z-index: 4;
        }

        .gpu-price-table__th-weichai {
            background-color: $orange-vivid;
            font-size: 1.28rem;
            font-weight: 700;
            padding: 0.72rem 1rem;
        }

        .gpu-price-table__th-mwm {
            background-color: $navy-price;
            font-size: 1.28rem;
            font-weight: 700;
            padding: 0.72rem 1rem;
        }

        .gpu-price-table__sub-row th {
            background-color: $navy-price;
            font-size: 0.88rem;
            font-weight: 700;
            padding: 0.7rem 0.85rem;
            white-space: nowrap;
        }

        tbody {
            tr {
                background-color: #ffffff;
                transition: background-color 0.14s ease;

                &:nth-child(even) {
                    background-color: $gray-price-row;

                    th.gpu-price-table__mw {
                        background-color: $gray-price-row;
                    }
                }

                &:hover {
                    background-color: #fff6ee;

                    th.gpu-price-table__mw {
                        background-color: #fff6ee;
                    }
                }
            }

            th.gpu-price-table__mw {
                position: sticky;
                inset-inline-start: 0;
                z-index: 2;
                background-color: #ffffff;
                color: $navy-price;
                font-size: 1.22rem;
                font-weight: 800;
                text-align: center;
                vertical-align: middle;
                padding: 1.15rem 1rem;
                border: none;
            }

            td.gpu-price-table__num {
                font-size: 1.08rem;
                font-weight: 400;
                color: $navy-price;
                text-align: center;
                vertical-align: middle;
                padding: 1.15rem 0.85rem;
                border: none;
                white-space: nowrap;

                &--orange {
                    font-weight: 700;
                    color: $orange-vivid;
                }

                &--bold {
                    font-weight: 700;
                    color: $navy-price;
                }
            }
        }
    }

    /* ==================== SLIDE 6: PROJECT FINANCING MODELS ==================== */
    .gpu-finance-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 0 1.35rem;
        margin-block-start: 0.5rem;

        @media (max-width: 780px) {
            grid-template-columns: 1fr;
            gap: 1.5rem;
        }
    }

    .gpu-finance-card {
        display: grid;
        grid-row: span 5;
        /* Same-cascade fallback before CSS subgrid */
        grid-template-rows: auto auto auto auto auto;
        grid-template-rows: subgrid;

        @media (max-width: 780px) {
            grid-row: auto;
            grid-template-rows: auto auto auto auto auto;
        }
    }

    .gpu-finance-card__head {
        background-color: $navy-finance;
        color: #ffffff;
        padding: 1.35rem 1.75rem 1.5rem;
    }

    .gpu-finance-card__num {
        display: block;
        font-size: 1.15rem;
        font-weight: 700;
        color: $orange-num;
        line-height: 1.2;
        margin-block-end: 0.45rem;
        font-variant-numeric: tabular-nums;
    }

    .gpu-finance-card__title {
        font-size: clamp(1.22rem, 1.9vw, 1.52rem);
        font-weight: 700;
        color: #ffffff;
        line-height: 1.22;
        margin: 0 0 0.55rem;
    }

    .gpu-finance-card__sub {
        font-size: 0.9rem;
        color: rgba(255, 255, 255, 0.88);
        margin: 0;
        line-height: 1.4;
    }

    .gpu-finance-card__band {
        padding: 1.25rem 1.75rem 1.45rem;

        &--gray {
            background-color: $gray-finance;
        }

        &--white {
            background-color: #ffffff;
        }

        h4 {
            font-size: 0.95rem;
            font-weight: 700;
            color: $orange-finance;
            margin: 0 0 0.45rem;
            line-height: 1.3;
        }

        p {
            font-size: 1.02rem;
            color: $navy-finance;
            margin: 0;
            line-height: 1.48;
        }
    }

    .gpu-finance-card__foot {
        background-color: $peach-foot;
        color: $orange-finance;
        font-size: 1.08rem;
        font-weight: 700;
        padding: 1.1rem 1.75rem;
        display: flex;
        align-items: center;
        line-height: 1.3;
    }

    .gpu-orange-divider {
        inline-size: 100%;
        block-size: 3px;
        background-color: $orange-finance;
        margin-block-start: 1.5rem;
    }

    /* ==================== SLIDE 7: ABOUT ENERGY PLUS ==================== */
    .gpu-stats-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 0.75rem;
        margin-block-end: 2.15rem;

        @media (max-width: 560px) {
            grid-template-columns: 1fr;
        }
    }

    .gpu-stat-box {
        background-color: $peach;
        padding: 1.25rem 1.75rem 1.35rem;
        display: flex;
        flex-direction: column;
    }

    .gpu-stat-box__val {
        font-size: clamp(2rem, 3.2vw, 2.75rem);
        font-weight: 800;
        color: #d74400;
        line-height: 1.08;
        font-variant-numeric: tabular-nums;
    }

    .gpu-stat-box__label {
        font-size: 0.94rem;
        color: $slate-muted;
        margin-block-start: 0.35rem;
        line-height: 1.35;
    }

    .gpu-about-columns {
        display: grid;
        grid-template-columns: minmax(0, 1.06fr) minmax(0, 0.94fr);
        gap: clamp(1.75rem, 3.2vw, 2.75rem);
        margin-block-end: 2rem;

        @media (max-width: 880px) {
            grid-template-columns: 1fr;
        }
    }

    .gpu-comp-list {
        display: flex;
        flex-direction: column;
        gap: 1.25rem;
    }

    .gpu-comp-item {
        border-inline-start: 4px solid #d74400;
        padding-inline-start: 1.25rem;
        padding-block: 0.15rem;

        h4 {
            font-size: 1.15rem;
            font-weight: 700;
            color: $navy-about;
            margin: 0 0 0.35rem;
            line-height: 1.28;
        }

        p {
            font-size: 1.02rem;
            color: $slate-muted;
            margin: 0;
            line-height: 1.5;
        }
    }

    .gpu-adv-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 0.75rem;

        @media (max-width: 480px) {
            grid-template-columns: 1fr;
        }
    }

    .gpu-adv-card {
        background-color: $peach-adv;
        border-inline-start: 3px solid #d84000;
        padding: 1rem 1.15rem 1.05rem;

        h4 {
            font-size: 1.02rem;
            font-weight: 700;
            color: #142044;
            margin: 0 0 0.35rem;
            line-height: 1.25;
        }

        p {
            font-size: 0.91rem;
            color: #49627c;
            margin: 0;
            line-height: 1.44;
        }
    }

    .gpu-responsibility-banner {
        background-color: $navy-about;
        color: #ffffff;
        padding: 1.35rem 1.75rem 1.45rem;

        h3 {
            font-size: clamp(1.1rem, 1.5vw, 1.28rem);
            font-weight: 700;
            color: #ffffff;
            margin: 0 0 0.45rem;
            line-height: 1.28;
        }

        p {
            font-size: clamp(0.92rem, 1.2vw, 1.02rem);
            color: rgba(255, 255, 255, 0.92);
            margin: 0;
            line-height: 1.48;
        }
    }

    /* ==================== SLIDE 8: SITE PLAN, CLOSING CTA & CONTACT STRIP ==================== */
    .gpu-closing {
        background-color: $gray-closing;
    }

    .gpu-closing__body {
        padding-block: clamp(2rem, 3.8vw, 2.75rem) clamp(2.5rem, 4.5vw, 3.5rem);
    }

    .gpu-closing__brand {
        margin-block-end: clamp(1.75rem, 3vw, 2.5rem);
    }

    .gpu-closing__logo {
        display: block;
        block-size: clamp(42px, 5vw, 60px);
        inline-size: auto;
        margin-block-end: 0.9rem;
    }

    .gpu-closing__rule {
        inline-size: 100%;
        block-size: 3px;
        background-color: $orange-rule;
    }

    .gpu-closing__visual {
        margin: 0 auto clamp(2rem, 3.2vw, 2.75rem);
        max-inline-size: 920px;

        img {
            display: block;
            inline-size: 100%;
            block-size: auto;
            aspect-ratio: 1280 / 800;
        }
    }

    .gpu-closing__copy {
        inline-size: 100%;
        margin-inline: 0;

        p {
            font-size: clamp(0.98rem, 1.22vw, 1.15rem);
            font-weight: 700;
            color: $navy-copy;
            line-height: 1.5;
            margin: 0 0 0.85rem;

            &:last-child {
                margin-block-end: 0;
            }
        }
    }

    .gpu-closing__cta {
        margin: 1.75rem 0 0;
    }

    .gpu-cta-btn {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        background-color: $orange;
        color: #ffffff;
        border: 2px solid $orange;
        border-radius: 6px;
        font-family: inherit;
        font-size: 1.05rem;
        font-weight: 700;
        padding: 0.85rem 2rem;
        cursor: pointer;
        transition: background-color 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease, transform 0.15s ease;

        &:hover {
            background-color: #be4306;
            border-color: #be4306;
            box-shadow: 0 6px 20px rgba(216, 78, 8, 0.3);
        }

        &:active {
            transform: translateY(1px);
        }

        &:focus-visible {
            outline: 3px solid $navy;
            outline-offset: 2px;
        }

        @media (max-width: 480px) {
            inline-size: 100%;
        }
    }

    .gpu-closing__bar {
        background-color: $navy-bar;
        color: #ffffff;
        padding-block: 1.35rem;
    }

    .gpu-closing__bar-inner {
        text-align: center;
    }

    .gpu-closing__contacts {
        display: flex;
        align-items: center;
        justify-content: center;
        flex-wrap: wrap;
        gap: 0.5rem 1rem;
        font-size: clamp(0.95rem, 1.35vw, 1.15rem);
        font-weight: 700;
        line-height: 1.4;
    }

    .gpu-closing__link {
        color: #ffffff;
        text-decoration: none;
        transition: color 0.16s ease;

        &:hover {
            color: $orange-light;
            text-decoration: underline;
        }
    }

    .gpu-closing__sep {
        color: rgba(255, 255, 255, 0.55);

        @media (max-width: 520px) {
            display: none;
        }
    }

    .gpu-closing__address {
        font-size: clamp(0.84rem, 1.05vw, 0.94rem);
        color: rgba(255, 255, 255, 0.88);
        margin: 0.45rem 0 0;
        line-height: 1.4;
    }
</style>
