<script>
    import { t } from 'svelte-i18n'
</script>

<div class="scheme-card">
    <svg
        viewBox="0 0 1120 350"
        class="scheme-svg"
        role="img"
        aria-label="{$t('power_centers_page.scheme_title')}: {$t('power_centers_page.scheme_subtitle')}"
        xmlns="http://www.w3.org/2000/svg"
    >
        <defs>
            <linearGradient id="epPipeYellow" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#FFD166" />
                <stop offset="55%" stop-color="#F4A226" />
                <stop offset="100%" stop-color="#C97A10" />
            </linearGradient>
            <linearGradient id="epSteelBody" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#9AA8B6" />
                <stop offset="50%" stop-color="#6F7F8F" />
                <stop offset="100%" stop-color="#4A5866" />
            </linearGradient>
            <linearGradient id="epSteelLight" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#D7DFE7" />
                <stop offset="55%" stop-color="#B0BDC9" />
                <stop offset="100%" stop-color="#8796A5" />
            </linearGradient>
            <linearGradient id="epDarkBase" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#3E4C59" />
                <stop offset="100%" stop-color="#222C36" />
            </linearGradient>
            <linearGradient id="epBlueMetal" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#5B8FB9" />
                <stop offset="50%" stop-color="#3B6E99" />
                <stop offset="100%" stop-color="#264C6E" />
            </linearGradient>
            <marker id="epArrowGreen" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
                <path d="M 0 1 L 9 5 L 0 9 z" fill="#2E7D5B" />
            </marker>
            <marker id="epArrowBlue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
                <path d="M 0 1 L 9 5 L 0 9 z" fill="#1F6AA5" />
            </marker>
            <marker id="epArrowOrange" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
                <path d="M 0 1 L 9 5 L 0 9 z" fill="#EA580C" />
            </marker>
        </defs>

        <!-- ===== 1. NATURAL GAS PIPE ===== -->
        <g transform="translate(36, 108)">
            <!-- Vertical riser -->
            <rect x="0" y="60" width="22" height="58" rx="3" fill="url(#epPipeYellow)" stroke="#8A5A10" stroke-width="1.4" />
            <!-- Horizontal pipe -->
            <rect x="0" y="54" width="128" height="22" rx="4" fill="url(#epPipeYellow)" stroke="#8A5A10" stroke-width="1.4" />
            <!-- Flanges -->
            <rect x="34" y="48" width="8" height="34" rx="2" fill="#D98A1A" stroke="#7A4E0C" stroke-width="1.2" />
            <rect x="86" y="48" width="8" height="34" rx="2" fill="#D98A1A" stroke="#7A4E0C" stroke-width="1.2" />
            <!-- Red shutoff valve -->
            <rect x="58" y="34" width="12" height="20" rx="2" fill="#64748B" stroke="#334155" stroke-width="1.2" />
            <rect x="40" y="28" width="48" height="8" rx="4" fill="#DC2626" stroke="#991B1B" stroke-width="1.2" />
            <!-- Pressure gauge -->
            <rect x="97" y="40" width="6" height="14" fill="#64748B" />
            <circle cx="100" cy="30" r="14" fill="#FFFFFF" stroke="#475569" stroke-width="2.5" />
            <circle cx="100" cy="30" r="2.2" fill="#1E293B" />
            <line x1="100" y1="30" x2="108" y2="23" stroke="#EA580C" stroke-width="2" stroke-linecap="round" />
            <!-- Ground shadow -->
            <ellipse cx="64" cy="122" rx="54" ry="5" fill="#CBD5E1" opacity="0.55" />
        </g>
        <text x="100" y="264" text-anchor="middle" class="lbl-title lbl-green">{$t('power_centers_page.scheme_gas_title')}</text>
        <text x="100" y="284" text-anchor="middle" class="lbl-sub">{$t('power_centers_page.scheme_gas_sub')}</text>

        <!-- Green Arrow: Gas -> Engine -->
        <line x1="176" y1="173" x2="254" y2="173" stroke="#2E7D5B" stroke-width="4" stroke-linecap="round" marker-end="url(#epArrowGreen)" />

        <!-- ===== 2. GAS ENGINE (GPU / GTU) ===== -->
        <g transform="translate(268, 86)">
            <!-- Exhaust manifold top -->
            <path d="M 38 30 L 38 14 Q 38 4 48 4 L 138 4 Q 148 4 148 14 L 148 30" fill="none" stroke="#64748B" stroke-width="10" stroke-linecap="round" />
            <path d="M 38 30 L 38 14 Q 38 4 48 4 L 138 4 Q 148 4 148 14 L 148 30" fill="none" stroke="#94A3B8" stroke-width="4" stroke-linecap="round" />
            <!-- Cylinder heads -->
            <rect x="44" y="24" width="22" height="24" rx="3" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <rect x="74" y="24" width="22" height="24" rx="3" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <rect x="104" y="24" width="22" height="24" rx="3" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <rect x="134" y="24" width="22" height="24" rx="3" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <!-- Left intake block -->
            <rect x="12" y="54" width="24" height="58" rx="4" fill="url(#epSteelBody)" stroke="#334155" stroke-width="1.5" />
            <!-- Main engine block -->
            <rect x="34" y="44" width="136" height="82" rx="6" fill="url(#epSteelBody)" stroke="#334155" stroke-width="1.6" />
            <!-- Inspection hatches -->
            <rect x="46" y="58" width="32" height="32" rx="3" fill="#475569" stroke="#94A3B8" stroke-width="1.2" />
            <rect x="86" y="58" width="32" height="32" rx="3" fill="#475569" stroke="#94A3B8" stroke-width="1.2" />
            <rect x="126" y="58" width="32" height="32" rx="3" fill="#475569" stroke="#94A3B8" stroke-width="1.2" />
            <!-- Accent bolts & gauge -->
            <circle cx="62" cy="74" r="6" fill="#CBD5E1" stroke="#334155" stroke-width="1.2" />
            <circle cx="102" cy="74" r="6" fill="#CBD5E1" stroke="#334155" stroke-width="1.2" />
            <circle cx="142" cy="74" r="6" fill="#F97316" stroke="#334155" stroke-width="1.2" />
            <!-- Right coupling -->
            <rect x="170" y="66" width="18" height="40" rx="3" fill="url(#epSteelLight)" stroke="#334155" stroke-width="1.4" />
            <!-- Heavy skid base -->
            <rect x="4" y="124" width="190" height="16" rx="4" fill="url(#epDarkBase)" />
            <ellipse cx="100" cy="146" rx="92" ry="6" fill="#CBD5E1" opacity="0.6" />
        </g>
        <text x="368" y="264" text-anchor="middle" class="lbl-title lbl-dark">{$t('power_centers_page.scheme_engine_title')}</text>
        <text x="368" y="284" text-anchor="middle" class="lbl-sub">{$t('power_centers_page.scheme_engine_sub')}</text>

        <!-- Blue Branched Path: Engine -> Generator -->
        <path d="M 464 150 L 504 150 L 504 82 L 560 82" fill="none" stroke="#1F6AA5" stroke-width="4" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#epArrowBlue)" />

        <!-- Orange Branched Path: Engine -> Heat Exchanger -->
        <path d="M 464 186 L 504 186 L 504 252 L 560 252" fill="none" stroke="#EA580C" stroke-width="4" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#epArrowOrange)" />

        <!-- ===== 3A. GENERATOR (TOP) ===== -->
        <g transform="translate(580, 26)">
            <!-- Top terminal box -->
            <rect x="64" y="0" width="46" height="22" rx="3" fill="url(#epSteelBody)" stroke="#334155" stroke-width="1.4" />
            <rect x="74" y="6" width="26" height="10" rx="2" fill="#3B82F6" opacity="0.65" />
            <!-- Main cylindrical stator housing -->
            <rect x="26" y="20" width="122" height="66" rx="10" fill="url(#epSteelLight)" stroke="#334155" stroke-width="1.5" />
            <!-- Cooling ribs -->
            <line x1="48" y1="22" x2="48" y2="84" stroke="#64748B" stroke-width="3" />
            <line x1="60" y1="22" x2="60" y2="84" stroke="#64748B" stroke-width="3" />
            <line x1="72" y1="22" x2="72" y2="84" stroke="#64748B" stroke-width="3" />
            <line x1="84" y1="22" x2="84" y2="84" stroke="#64748B" stroke-width="3" />
            <line x1="96" y1="22" x2="96" y2="84" stroke="#64748B" stroke-width="3" />
            <line x1="108" y1="22" x2="108" y2="84" stroke="#64748B" stroke-width="3" />
            <line x1="120" y1="22" x2="120" y2="84" stroke="#64748B" stroke-width="3" />
            <!-- End caps -->
            <rect x="10" y="34" width="16" height="38" rx="4" fill="url(#epBlueMetal)" stroke="#1E3A5F" stroke-width="1.4" />
            <rect x="148" y="30" width="18" height="46" rx="5" fill="url(#epBlueMetal)" stroke="#1E3A5F" stroke-width="1.4" />
            <!-- Mounting base -->
            <rect x="14" y="86" width="148" height="11" rx="3" fill="url(#epDarkBase)" />
        </g>
        <text x="668" y="148" text-anchor="middle" class="lbl-title lbl-blue">{$t('power_centers_page.scheme_gen_title')}</text>
        <text x="668" y="167" text-anchor="middle" class="lbl-sub">{$t('power_centers_page.scheme_gen_sub')}</text>

        <!-- Blue Arrow: Generator -> Consumers -->
        <line x1="760" y1="82" x2="836" y2="82" stroke="#1F6AA5" stroke-width="4" stroke-linecap="round" marker-end="url(#epArrowBlue)" />

        <!-- ===== 4A. ELECTRICITY / CONSUMERS (TOP RIGHT) ===== -->
        <g transform="translate(856, 22)">
            <!-- Factory chimneys -->
            <rect x="116" y="4" width="14" height="42" rx="2" fill="#94A3B8" stroke="#475569" stroke-width="1.3" />
            <rect x="136" y="14" width="12" height="32" rx="2" fill="#94A3B8" stroke="#475569" stroke-width="1.3" />
            <!-- Sawtooth industrial roof + building -->
            <path d="M 14 48 L 46 28 L 46 48 L 78 28 L 78 48 L 110 28 L 110 48 L 158 48 L 158 98 L 14 98 Z" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.5" />
            <!-- Side office wing -->
            <rect x="110" y="48" width="48" height="50" fill="url(#epBlueMetal)" stroke="#1E3A5F" stroke-width="1.4" />
            <!-- Lit windows -->
            <rect x="26" y="60" width="18" height="14" rx="2" fill="#FDE047" stroke="#CA8A04" stroke-width="1" />
            <rect x="52" y="60" width="18" height="14" rx="2" fill="#FDE047" stroke="#CA8A04" stroke-width="1" />
            <rect x="78" y="60" width="18" height="14" rx="2" fill="#FDE047" stroke="#CA8A04" stroke-width="1" />
            <rect x="120" y="58" width="12" height="12" rx="1.5" fill="#FDE047" />
            <rect x="138" y="58" width="12" height="12" rx="1.5" fill="#FDE047" />
            <rect x="120" y="76" width="12" height="12" rx="1.5" fill="#FDE047" />
            <rect x="138" y="76" width="12" height="12" rx="1.5" fill="#FDE047" />
            <!-- Gate -->
            <rect x="46" y="80" width="28" height="18" rx="1.5" fill="#334155" />
            <!-- Lightning badge -->
            <circle cx="24" cy="24" r="14" fill="#1F6AA5" />
            <path d="M 26 14 L 18 25 L 24 25 L 22 34 L 30 23 L 24 23 Z" fill="#FDE047" />
            <!-- Ground -->
            <rect x="6" y="98" width="160" height="5" rx="2.5" fill="#94A3B8" />
        </g>
        <text x="942" y="148" text-anchor="middle" class="lbl-title lbl-blue">{$t('power_centers_page.scheme_elec_title')}</text>
        <text x="942" y="167" text-anchor="middle" class="lbl-sub">{$t('power_centers_page.scheme_elec_sub')}</text>

        <!-- ===== 3B. HEAT EXCHANGER (BOTTOM) ===== -->
        <g transform="translate(580, 198)">
            <!-- Top inlet nozzle -->
            <path d="M 42 20 L 42 8 Q 42 0 50 0 L 62 0" fill="none" stroke="#EA580C" stroke-width="8" stroke-linecap="round" />
            <!-- Cylindrical heat exchanger tank -->
            <rect x="20" y="20" width="134" height="58" rx="22" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.6" />
            <!-- End weld seams -->
            <line x1="42" y1="21" x2="42" y2="77" stroke="#64748B" stroke-width="2" />
            <line x1="132" y1="21" x2="132" y2="77" stroke="#64748B" stroke-width="2" />
            <!-- Internal heat coil accent -->
            <path d="M 56 49 Q 66 36 76 49 T 96 49 T 116 49" fill="none" stroke="#EA580C" stroke-width="3.2" stroke-linecap="round" />
            <!-- Supports -->
            <rect x="44" y="76" width="16" height="14" rx="2" fill="#475569" />
            <rect x="114" y="76" width="16" height="14" rx="2" fill="#475569" />
            <!-- Base plate -->
            <rect x="24" y="88" width="126" height="9" rx="3" fill="#EA580C" />
        </g>
        <text x="668" y="320" text-anchor="middle" class="lbl-title lbl-orange">{$t('power_centers_page.scheme_hx_title')}</text>
        <text x="668" y="339" text-anchor="middle" class="lbl-sub">{$t('power_centers_page.scheme_hx_sub')}</text>

        <!-- Orange Arrow: Heat Exchanger -> Thermal Energy -->
        <line x1="760" y1="252" x2="836" y2="252" stroke="#EA580C" stroke-width="4" stroke-linecap="round" marker-end="url(#epArrowOrange)" />

        <!-- ===== 4B. THERMAL ENERGY / RADIATOR (BOTTOM RIGHT) ===== -->
        <g transform="translate(866, 194)">
            <!-- Rising heat waves -->
            <path d="M 42 20 Q 36 12 42 4" fill="none" stroke="#EA580C" stroke-width="3" stroke-linecap="round" />
            <path d="M 76 20 Q 70 12 76 4" fill="none" stroke="#EA580C" stroke-width="3" stroke-linecap="round" />
            <path d="M 110 20 Q 104 12 110 4" fill="none" stroke="#EA580C" stroke-width="3" stroke-linecap="round" />
            <!-- Left hot inlet pipe -->
            <path d="M 0 38 L 16 38" stroke="#EA580C" stroke-width="7" stroke-linecap="round" />
            <!-- Right return pipe -->
            <path d="M 136 84 L 154 84 L 154 96" fill="none" stroke="#2563EB" stroke-width="7" stroke-linecap="round" stroke-linejoin="round" />
            <!-- Radiator fins -->
            <rect x="16" y="30" width="15" height="62" rx="6" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <rect x="35" y="30" width="15" height="62" rx="6" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <rect x="54" y="30" width="15" height="62" rx="6" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <rect x="73" y="30" width="15" height="62" rx="6" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <rect x="92" y="30" width="15" height="62" rx="6" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <rect x="111" y="30" width="15" height="62" rx="6" fill="url(#epSteelLight)" stroke="#475569" stroke-width="1.4" />
            <!-- Cross bars -->
            <rect x="14" y="39" width="114" height="5" fill="#94A3B8" opacity="0.65" />
            <rect x="14" y="78" width="114" height="5" fill="#94A3B8" opacity="0.65" />
        </g>
        <text x="942" y="320" text-anchor="middle" class="lbl-title lbl-orange">{$t('power_centers_page.scheme_heat_title')}</text>
        <text x="942" y="339" text-anchor="middle" class="lbl-sub">{$t('power_centers_page.scheme_heat_sub')}</text>
    </svg>
</div>

<style lang="scss">
    .scheme-card {
        background: #f8f9fb;
        border: 1px solid #e2e7ee;
        border-radius: 14px;
        padding: 28px 24px 20px;
        overflow-x: auto;
        -webkit-overflow-scrolling: touch;

        @media (max-width: 768px) {
            padding: 18px 12px 14px;
        }
    }

    .scheme-svg {
        display: block;
        width: 100%;
        min-width: 680px;
        height: auto;
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    .lbl-title {
        font-size: 16px;
        font-weight: 700;
    }

    .lbl-sub {
        font-size: 12.5px;
        font-weight: 400;
        fill: #64748b;
    }

    .lbl-green {
        fill: #246b4d;
    }

    .lbl-dark {
        fill: #1e293b;
    }

    .lbl-blue {
        fill: #1f6aa5;
    }

    .lbl-orange {
        fill: #ea580c;
    }
</style>
