<script setup>
import { ref, computed } from "vue";
import {
    Hammer,
    Paintbrush,
    Ruler,
    Layers,
    Brush,
    Image as ImageIcon,
    Phone,
    Mail,
    User,
    Award,
    Calendar,
    Check,
    ChevronRight,
    Wrench,
    Home,
    Shield,
    Star,
    Send,
    MapPin,
    Calculator,
    X,
} from "lucide-vue-next";

const master = {
    name: "Саитов Комиль",
    experience: 20,
    tagline: "Мастер универсальных дел",
    description:
        "Выполняю полный спектр отделочных и ремонтных работ: от черновой подготовки до чистовой отделки. Качество, соблюдение сроков и честные цены — мой принцип работы более 20 лет.",
    features: [
        {
            icon: Award,
            title: "Опыт 20+ лет",
            text: "Тысячи выполненных объектов",
        },
        {
            icon: Shield,
            title: "Гарантия качества",
            text: "Отвечаю за каждый шов",
        },
        { icon: Calendar, title: "Точные сроки", text: "Сдаю работы вовремя" },
        { icon: Star, title: "Честные цены", text: "Без скрытых доплат" },
    ],
};

const priceCategories = [
    {
        title: "Черновые работы",
        icon: Hammer,
        items: [
            { name: "Грунтование стен и полов", price: 100, unit: "за слой" },
            { name: "Штукатурка по маякам (до 3 см)", price: 1500, unit: "м²" },
            { name: "Стяжка по маякам (до 5 см)", price: 1200, unit: "м²" },
            {
                name: "Перегородка из пеноблока / пазогребня",
                price: 1000,
                unit: "м²",
            },
            { name: "Перегородка из ГКЛ (1 слой)", price: 1000, unit: "м²" },
            { name: "Изоляция перегородок (до 10 см)", price: 500, unit: "м²" },
        ],
    },
    {
        title: "Чистовая отделка",
        icon: Paintbrush,
        items: [
            { name: "Выравнивание стен под линейку", price: 1000, unit: "м²" },
            { name: "Шпатлёвка", price: 250, unit: "слой / м²" },
            { name: "Шкурка под лампу", price: 250, unit: "слой / м²" },
            { name: "Поклейка обоев", price: 500, unit: "м²" },
            { name: "Покраска стен", price: 300, unit: "слой" },
        ],
    },
    {
        title: "Плиточные работы",
        icon: Layers,
        items: [
            {
                name: "Укладка плитки (формат от 3 до 7)",
                price: 3000,
                unit: "м²",
            },
            { name: "Затирка швов", price: 200, unit: "м²" },
            { name: "Декоративные элементы", price: 0, unit: "договорная" },
        ],
    },
];

const portfolio = [
    {
        title: "Квартира-студия, 42 м²",
        category: "Комплексный ремонт",
        img: "https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?w=800&q=80",
    },
    {
        title: "Ванная комната под ключ",
        category: "Плитка и сантехника",
        img: "https://images.unsplash.com/photo-1552321554-5fefe8c9ef14?w=800&q=80",
    },
    {
        title: "Двухкомнатная, отделка",
        category: "Чистовая отделка",
        img: "https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=800&q=80",
    },
    {
        title: "Кухня-гостиная",
        category: "Перепланировка",
        img: "https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?w=800&q=80",
    },
    {
        title: "Детская комната",
        category: "Покраска и обои",
        img: "https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=800&q=80",
    },
    {
        title: "Прихожая с нишами",
        category: "ГКЛ конструкции",
        img: "https://images.unsplash.com/photo-1615873968403-89e068629265?w=800&q=80",
    },
];

// Calculator
const showCalculator = ref(false);
const calcItems = ref([]);

const addCalcItem = () => {
    calcItems.value.push({ work: null, area: 1, price: 0 });
};

const removeCalcItem = (index) => {
    calcItems.value.splice(index, 1);
};

const updateWork = (index, workName) => {
    const item = calcItems.value[index];
    item.work = workName;

    // Find price
    for (const cat of priceCategories) {
        const found = cat.items.find((i) => i.name === workName);
        if (found) {
            item.price = found.price;
            break;
        }
    }
};

const totalCost = computed(() => {
    return calcItems.value.reduce((sum, item) => {
        return sum + item.price * item.area;
    }, 0);
});

const formatPrice = (price) => {
    return new Intl.NumberFormat("ru-RU").format(price);
};
</script>

<template>
    <div class="app">
        <!-- HEADER -->
        <header class="header">
            <div class="container header__inner">
                <a href="#" class="logo">
                    <Wrench class="logo__icon" />
                    <span>Мастер<span class="logo__accent">Про</span></span>
                </a>
                <nav class="nav">
                    <a href="#about">О мастере</a>
                    <a href="#price">Прайс</a>
                    <a href="#portfolio">Примеры</a>
                    <a href="#contacts">Контакты</a>
                </nav>
                <button
                    @click="showCalculator = true"
                    class="btn btn--primary btn--sm header__cta"
                >
                    <Calculator :size="16" />
                    Калькулятор
                </button>
            </div>
        </header>

        <!-- HERO -->
        <section class="hero">
            <div class="container hero__inner">
                <div class="hero__content">
                    <span class="hero__badge">
                        <Award :size="16" />
                        Опыт более {{ master.experience }} лет
                    </span>
                    <h1 class="hero__title">
                        {{ master.name }} —<br />
                        <span class="hero__accent">{{ master.tagline }}</span>
                    </h1>
                    <p class="hero__subtitle">
                        Полный цикл отделочных работ: от черновой подготовки до
                        чистовой отделки. Работаю сам, без посредников.
                    </p>
                    <div class="hero__actions">
                        <button
                            @click="showCalculator = true"
                            class="btn btn--primary"
                        >
                            <Calculator :size="18" />
                            Рассчитать стоимость
                        </button>
                        <a href="#portfolio" class="btn btn--ghost">
                            <ImageIcon :size="18" />
                            Портфолио
                        </a>
                    </div>
                </div>
                <div class="hero__visual">
                    <div class="hero__card">
                        <Home :size="48" />
                        <div>
                            <div class="hero__card-num">Много</div>
                            <div class="hero__card-text">успешных объектов</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ABOUT -->
        <section id="about" class="section">
            <div class="container">
                <div class="section__head">
                    <span class="section__tag"
                        ><User :size="16" /> О мастере</span
                    >
                    <h2 class="section__title">Профессионал своего дела</h2>
                    <p class="section__desc">{{ master.description }}</p>
                </div>
                <div class="features">
                    <div
                        v-for="(f, i) in master.features"
                        :key="i"
                        class="feature"
                    >
                        <div class="feature__icon">
                            <component :is="f.icon" :size="28" />
                        </div>
                        <h3 class="feature__title">{{ f.title }}</h3>
                        <p class="feature__text">{{ f.text }}</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- PRICE -->
        <section id="price" class="section section--alt">
            <div class="container">
                <div class="section__head">
                    <span class="section__tag"
                        ><Ruler :size="16" /> Прайс-лист</span
                    >
                    <h2 class="section__title">Стоимость работ</h2>
                    <p class="section__desc">
                        Фиксированные расценки. Итоговая смета согласовывается
                        до начала работ.
                    </p>
                </div>

                <div class="price-grid">
                    <div
                        v-for="(cat, idx) in priceCategories"
                        :key="idx"
                        class="price-card"
                    >
                        <div class="price-card__head">
                            <div class="price-card__icon">
                                <component :is="cat.icon" :size="28" />
                            </div>
                            <h3 class="price-card__title">{{ cat.title }}</h3>
                        </div>
                        <ul class="price-list">
                            <li
                                v-for="(item, j) in cat.items"
                                :key="j"
                                class="price-item"
                            >
                                <div class="price-item__info">
                                    <Check
                                        class="price-item__check"
                                        :size="18"
                                    />
                                    <span class="price-item__name">{{
                                        item.name
                                    }}</span>
                                </div>
                                <div class="price-item__cost">
                                    <span class="price-item__val"
                                        >{{ formatPrice(item.price) }} ₽</span
                                    >
                                    <span
                                        v-if="item.unit && item.price > 0"
                                        class="price-item__unit"
                                        >/ {{ item.unit }}</span
                                    >
                                </div>
                            </li>
                        </ul>
                    </div>
                </div>

                <p class="price-note">
                    * Точная стоимость зависит от объёма, сложности и условий
                    объекта. Выезд на замер — бесплатно.
                </p>
            </div>
        </section>

        <!-- PORTFOLIO -->
        <section id="portfolio" class="section">
            <div class="container">
                <div class="section__head">
                    <span class="section__tag"
                        ><Brush :size="16" /> Портфолио</span
                    >
                    <h2 class="section__title">Примеры работ</h2>
                </div>

                <div class="portfolio">
                    <article
                        v-for="(p, i) in portfolio"
                        :key="i"
                        class="portfolio__card"
                    >
                        <div class="portfolio__img">
                            <img :src="p.img" :alt="p.title" loading="lazy" />
                            <span class="portfolio__cat">{{ p.category }}</span>
                        </div>
                        <div class="portfolio__body">
                            <h3 class="portfolio__title">{{ p.title }}</h3>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- CONTACTS -->
        <section id="contacts" class="section section--alt">
            <div class="container">
                <div class="section__head">
                    <span class="section__tag"
                        ><Phone :size="16" /> Контакты</span
                    >
                    <h2 class="section__title">Свяжитесь со мной</h2>
                    <p class="section__desc">
                        Обсудим ваш объект, рассчитаю смету и подскажу
                        оптимальное решение.
                    </p>
                </div>

                <div class="contacts">
                    <a href="tel:+79018519746" class="contact-card">
                        <div class="contact-card__icon">
                            <Phone :size="28" />
                        </div>
                        <div>
                            <div class="contact-card__label">Телефон</div>
                            <div class="contact-card__val">
                                +7 (901) 851-97-46
                            </div>
                        </div>
                    </a>
                    <div class="contact-card">
                        <div class="contact-card__icon">
                            <MapPin :size="28" />
                        </div>
                        <div>
                            <div class="contact-card__label">Регион</div>
                            <div class="contact-card__val">Москва и МО</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- FOOTER -->
        <footer class="footer">
            <div class="container footer__inner">
                <div class="footer__info">
                    <div class="footer__phone">
                        <Phone :size="16" />
                        <a href="tel:+79018519746">+7 (901) 851-97-46</a>
                    </div>
                    <div class="footer__location">
                        <MapPin :size="16" />
                        <span>Москва и МО</span>
                    </div>
                </div>
                <p class="footer__copy">
                    © {{ new Date().getFullYear() }} {{ master.name }}
                </p>
            </div>
        </footer>

        <!-- CALCULATOR MODAL -->
        <Teleport to="body">
            <div
                v-if="showCalculator"
                class="modal-overlay"
                @click.self="showCalculator = false"
            >
                <div class="modal">
                    <div class="modal__header">
                        <h2 class="modal__title">
                            <Calculator :size="24" />
                            Калькулятор стоимости
                        </h2>
                        <button
                            @click="showCalculator = false"
                            class="modal__close"
                        >
                            <X :size="24" />
                        </button>
                    </div>

                    <div class="modal__body">
                        <div v-if="calcItems.length === 0" class="calc-empty">
                            <Calculator :size="48" />
                            <p>Добавьте работы для расчёта</p>
                        </div>

                        <div v-else class="calc-list">
                            <div
                                v-for="(item, index) in calcItems"
                                :key="index"
                                class="calc-item"
                            >
                                <div class="calc-item__row">
                                    <select
                                        v-model="item.work"
                                        @change="updateWork(index, item.work)"
                                        class="calc-select"
                                    >
                                        <option value="">
                                            Выберите работу
                                        </option>
                                        <optgroup
                                            v-for="cat in priceCategories"
                                            :key="cat.title"
                                            :label="cat.title"
                                        >
                                            <option
                                                v-for="work in cat.items"
                                                :key="work.name"
                                                :value="work.name"
                                            >
                                                {{ work.name }}
                                            </option>
                                        </optgroup>
                                    </select>
                                    <button
                                        @click="removeCalcItem(index)"
                                        class="calc-remove"
                                    >
                                        <X :size="18" />
                                    </button>
                                </div>
                                <div class="calc-item__row">
                                    <input
                                        v-model.number="item.area"
                                        type="number"
                                        min="0.1"
                                        step="0.1"
                                        placeholder="Площадь/количество"
                                        class="calc-input"
                                    />
                                    <div class="calc-item__price">
                                        {{
                                            formatPrice(item.price * item.area)
                                        }}
                                        ₽
                                    </div>
                                </div>
                            </div>
                        </div>

                        <button
                            @click="addCalcItem"
                            class="btn btn--ghost btn--full"
                        >
                            <Check :size="18" />
                            Добавить работу
                        </button>

                        <div v-if="calcItems.length > 0" class="calc-total">
                            <div class="calc-total__label">Итого:</div>
                            <div class="calc-total__value">
                                {{ formatPrice(totalCost) }} ₽
                            </div>
                        </div>

                        <p class="calc-note">
                            * Расчёт примерный. Точная стоимость после осмотра
                            объекта.
                        </p>
                    </div>
                </div>
            </div>
        </Teleport>
    </div>
</template>

<style>
/* ===== RESET & BASE ===== */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
html {
    scroll-behavior: smooth;
}
body {
    font-family:
        "Inter",
        -apple-system,
        BlinkMacSystemFont,
        "Segoe UI",
        Roboto,
        sans-serif;
    color: #0f172a;
    background: #f8fafc;
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
}
a {
    color: inherit;
    text-decoration: none;
}
img {
    max-width: 100%;
    display: block;
}

:root {
    --blue-50: #eff6ff;
    --blue-100: #dbeafe;
    --blue-200: #bfdbfe;
    --blue-300: #93c5fd;
    --blue-500: #3b82f6;
    --blue-600: #2563eb;
    --blue-700: #1d4ed8;
    --blue-800: #1e40af;
    --blue-900: #1e3a8a;
    --text: #0f172a;
    --muted: #64748b;
    --bg: #f8fafc;
    --bg-alt: #ffffff;
    --border: #e2e8f0;
    --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.06);
    --shadow: 0 10px 30px -10px rgba(30, 58, 138, 0.15);
    --shadow-lg: 0 20px 50px -15px rgba(30, 58, 138, 0.25);
    --radius: 14px;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* ===== BUTTONS ===== */
.btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 14px 26px;
    border-radius: 12px;
    font-weight: 600;
    font-size: 15px;
    cursor: pointer;
    transition:
        transform 0.15s ease,
        box-shadow 0.2s ease,
        background 0.2s ease;
    border: 2px solid transparent;
    white-space: nowrap;
}
.btn--primary {
    background: linear-gradient(135deg, var(--blue-600), var(--blue-800));
    color: #fff;
    box-shadow: 0 8px 20px -8px rgba(37, 99, 235, 0.6);
}
.btn--primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 25px -8px rgba(37, 99, 235, 0.7);
}
.btn--ghost {
    background: #fff;
    color: var(--blue-800);
    border-color: var(--blue-200);
}
.btn--ghost:hover {
    background: var(--blue-50);
    border-color: var(--blue-500);
}
.btn--sm {
    padding: 10px 18px;
    font-size: 14px;
}
.btn--full {
    width: 100%;
    justify-content: center;
}

/* ===== HEADER ===== */
.header {
    position: sticky;
    top: 0;
    z-index: 50;
    background: rgba(255, 255, 255, 0.85);
    backdrop-filter: saturate(180%) blur(14px);
    border-bottom: 1px solid var(--border);
}
.header__inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 16px 20px;
    gap: 20px;
}
.logo {
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: 800;
    font-size: 20px;
    color: var(--blue-900);
}
.logo__icon {
    width: 36px;
    height: 36px;
    padding: 7px;
    background: linear-gradient(135deg, var(--blue-600), var(--blue-800));
    color: #fff;
    border-radius: 10px;
}
.logo__accent {
    color: var(--blue-600);
}
.nav {
    display: flex;
    gap: 28px;
}
.nav a {
    font-weight: 500;
    color: var(--text);
    transition: color 0.15s;
    font-size: 15px;
}
.nav a:hover {
    color: var(--blue-700);
}

/* ===== HERO ===== */
.hero {
    background:
        radial-gradient(
            1200px 500px at 80% -10%,
            rgba(59, 130, 246, 0.25),
            transparent 60%
        ),
        radial-gradient(
            800px 400px at 0% 100%,
            rgba(30, 58, 138, 0.15),
            transparent 60%
        ),
        linear-gradient(180deg, #f8fafc 0%, #eff6ff 100%);
    padding: 90px 0 110px;
    overflow: hidden;
}
.hero__inner {
    display: grid;
    grid-template-columns: 1.3fr 1fr;
    gap: 60px;
    align-items: center;
}
.hero__badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 16px;
    background: #fff;
    border: 1px solid var(--blue-200);
    color: var(--blue-800);
    border-radius: 999px;
    font-size: 14px;
    font-weight: 600;
    box-shadow: var(--shadow-sm);
    margin-bottom: 24px;
}
.hero__title {
    font-size: clamp(36px, 5vw, 60px);
    line-height: 1.1;
    font-weight: 800;
    color: var(--blue-900);
    letter-spacing: -0.02em;
    margin-bottom: 20px;
}
.hero__accent {
    background: linear-gradient(135deg, var(--blue-600), var(--blue-800));
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
}
.hero__subtitle {
    font-size: 18px;
    color: var(--muted);
    max-width: 560px;
    margin-bottom: 32px;
}
.hero__actions {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
}

.hero__visual {
    display: flex;
    justify-content: center;
    align-items: center;
}
.hero__card {
    display: flex;
    align-items: center;
    gap: 20px;
    padding: 28px 36px;
    background: #fff;
    border-radius: 20px;
    box-shadow: var(--shadow-lg);
    border: 1px solid var(--blue-100);
    color: var(--blue-700);
    transform: rotate(-3deg);
    transition: transform 0.3s;
}
.hero__card:hover {
    transform: rotate(0deg);
}
.hero__card-num {
    font-size: 42px;
    font-weight: 800;
    line-height: 1;
    color: var(--blue-900);
}
.hero__card-text {
    color: var(--muted);
    font-weight: 500;
}

/* ===== SECTIONS ===== */
.section {
    padding: 90px 0;
}
.section--alt {
    background: var(--bg-alt);
}
.section__head {
    text-align: center;
    max-width: 720px;
    margin: 0 auto 56px;
}
.section__tag {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 6px 14px;
    background: var(--blue-100);
    color: var(--blue-800);
    border-radius: 999px;
    font-size: 13px;
    font-weight: 600;
    margin-bottom: 16px;
}
.section__title {
    font-size: clamp(28px, 3.5vw, 42px);
    font-weight: 800;
    color: var(--blue-900);
    margin-bottom: 14px;
    letter-spacing: -0.02em;
}
.section__desc {
    color: var(--muted);
    font-size: 17px;
}

/* ===== FEATURES ===== */
.features {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 24px;
}
.feature {
    background: #fff;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 28px;
    transition:
        transform 0.2s,
        box-shadow 0.2s,
        border-color 0.2s;
}
.feature:hover {
    transform: translateY(-4px);
    box-shadow: var(--shadow);
    border-color: var(--blue-200);
}
.feature__icon {
    width: 56px;
    height: 56px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, var(--blue-100), var(--blue-50));
    color: var(--blue-700);
    border-radius: 14px;
    margin-bottom: 18px;
}
.feature__title {
    font-size: 18px;
    font-weight: 700;
    margin-bottom: 8px;
    color: var(--blue-900);
}
.feature__text {
    color: var(--muted);
    font-size: 15px;
}

/* ===== PRICE ===== */
.price-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}
.price-card {
    background: #fff;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transition:
        transform 0.2s,
        box-shadow 0.2s;
}
.price-card:hover {
    transform: translateY(-4px);
    box-shadow: var(--shadow);
}
.price-card__head {
    padding: 24px;
    background: linear-gradient(135deg, var(--blue-700), var(--blue-900));
    color: #fff;
    display: flex;
    align-items: center;
    gap: 14px;
}
.price-card__icon {
    width: 48px;
    height: 48px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(255, 255, 255, 0.15);
    border-radius: 12px;
}
.price-card__title {
    font-size: 19px;
    font-weight: 700;
}
.price-list {
    list-style: none;
    padding: 8px 0;
}
.price-item {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 16px;
    padding: 16px 24px;
    border-bottom: 1px solid var(--border);
    transition: background 0.15s;
}
.price-item:last-child {
    border-bottom: none;
}
.price-item:hover {
    background: var(--blue-50);
}
.price-item__info {
    display: flex;
    gap: 10px;
    align-items: flex-start;
    flex: 1;
}
.price-item__check {
    color: var(--blue-600);
    flex-shrink: 0;
    margin-top: 2px;
}
.price-item__name {
    font-size: 15px;
    font-weight: 500;
}
.price-item__cost {
    text-align: right;
    white-space: nowrap;
}
.price-item__val {
    font-size: 17px;
    font-weight: 700;
    color: var(--blue-800);
}
.price-item__unit {
    font-size: 13px;
    color: var(--muted);
}

.price-note {
    text-align: center;
    color: var(--muted);
    font-size: 14px;
    margin-top: 32px;
    font-style: italic;
}

/* ===== PORTFOLIO ===== */
.portfolio {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}
.portfolio__card {
    background: #fff;
    border-radius: var(--radius);
    overflow: hidden;
    border: 1px solid var(--border);
    transition:
        transform 0.25s,
        box-shadow 0.25s;
    cursor: pointer;
}
.portfolio__card:hover {
    transform: translateY(-6px);
    box-shadow: var(--shadow-lg);
}
.portfolio__img {
    position: relative;
    aspect-ratio: 4 / 3;
    overflow: hidden;
    background: var(--blue-100);
}
.portfolio__img img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.4s ease;
}
.portfolio__card:hover .portfolio__img img {
    transform: scale(1.06);
}
.portfolio__cat {
    position: absolute;
    top: 14px;
    left: 14px;
    padding: 6px 12px;
    background: rgba(30, 58, 138, 0.9);
    color: #fff;
    font-size: 12px;
    font-weight: 600;
    border-radius: 999px;
    backdrop-filter: blur(6px);
}
.portfolio__body {
    padding: 18px 20px;
}
.portfolio__title {
    font-size: 16px;
    font-weight: 700;
    color: var(--blue-900);
}

/* ===== CONTACTS ===== */
.contacts {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    max-width: 700px;
    margin: 0 auto;
}
.contact-card {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 24px;
    background: #fff;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    transition:
        transform 0.2s,
        box-shadow 0.2s,
        border-color 0.2s;
}
.contact-card:hover {
    transform: translateY(-3px);
    box-shadow: var(--shadow);
    border-color: var(--blue-300);
}
.contact-card__icon {
    width: 56px;
    height: 56px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, var(--blue-600), var(--blue-800));
    color: #fff;
    border-radius: 14px;
    flex-shrink: 0;
}
.contact-card__label {
    font-size: 13px;
    color: var(--muted);
    margin-bottom: 2px;
}
.contact-card__val {
    font-size: 16px;
    font-weight: 700;
    color: var(--blue-900);
}

/* ===== FOOTER ===== */
.footer {
    background: var(--blue-900);
    color: #cbd5e1;
    padding: 24px 0;
}
.footer__inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 16px;
}
.footer__info {
    display: flex;
    gap: 24px;
    align-items: center;
}
.footer__phone,
.footer__location {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 14px;
}
.footer__phone a {
    color: #fff;
    font-weight: 600;
    transition: color 0.2s;
}
.footer__phone a:hover {
    color: var(--blue-300);
}
.footer__copy {
    font-size: 14px;
}

/* ===== MODAL ===== */
.modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.6);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 100;
    padding: 20px;
    animation: fadeIn 0.2s ease;
}

@keyframes fadeIn {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}

.modal {
    background: #fff;
    border-radius: 20px;
    max-width: 600px;
    width: 100%;
    max-height: 90vh;
    overflow-y: auto;
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
    animation: slideUp 0.3s ease;
}

@keyframes slideUp {
    from {
        transform: translateY(20px);
        opacity: 0;
    }
    to {
        transform: translateY(0);
        opacity: 1;
    }
}

.modal__header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 24px;
    border-bottom: 1px solid var(--border);
    position: sticky;
    top: 0;
    background: #fff;
    z-index: 10;
}

.modal__title {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 20px;
    font-weight: 700;
    color: var(--blue-900);
}

.modal__close {
    width: 36px;
    height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--blue-50);
    border: none;
    border-radius: 10px;
    cursor: pointer;
    color: var(--blue-700);
    transition: background 0.2s;
}

.modal__close:hover {
    background: var(--blue-100);
}

.modal__body {
    padding: 24px;
}

.calc-empty {
    text-align: center;
    padding: 40px 20px;
    color: var(--muted);
}

.calc-empty svg {
    margin-bottom: 16px;
    opacity: 0.5;
}

.calc-list {
    display: flex;
    flex-direction: column;
    gap: 16px;
    margin-bottom: 20px;
}

.calc-item {
    background: var(--blue-50);
    border: 1px solid var(--blue-200);
    border-radius: 12px;
    padding: 16px;
}

.calc-item__row {
    display: flex;
    gap: 12px;
    align-items: center;
    margin-bottom: 12px;
}

.calc-item__row:last-child {
    margin-bottom: 0;
}

.calc-select,
.calc-input {
    flex: 1;
    padding: 12px 16px;
    border: 1px solid var(--border);
    border-radius: 10px;
    font-size: 15px;
    background: #fff;
    color: var(--text);
    transition: border-color 0.2s;
}

.calc-select:focus,
.calc-input:focus {
    outline: none;
    border-color: var(--blue-500);
}

.calc-remove {
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 10px;
    cursor: pointer;
    color: #ef4444;
    transition: all 0.2s;
}

.calc-remove:hover {
    background: #fef2f2;
    border-color: #ef4444;
}

.calc-item__price {
    padding: 12px 20px;
    background: linear-gradient(135deg, var(--blue-600), var(--blue-800));
    color: #fff;
    border-radius: 10px;
    font-weight: 700;
    font-size: 16px;
    white-space: nowrap;
}

.calc-total {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
    background: linear-gradient(135deg, var(--blue-700), var(--blue-900));
    color: #fff;
    border-radius: 12px;
    margin-top: 20px;
}

.calc-total__label {
    font-size: 18px;
    font-weight: 600;
}

.calc-total__value {
    font-size: 28px;
    font-weight: 800;
}

.calc-note {
    text-align: center;
    color: var(--muted);
    font-size: 13px;
    margin-top: 16px;
    font-style: italic;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
    .features {
        grid-template-columns: repeat(2, 1fr);
    }
    .price-grid {
        grid-template-columns: 1fr 1fr;
    }
    .portfolio {
        grid-template-columns: 1fr 1fr;
    }
}

@media (max-width: 768px) {
    .nav {
        display: none;
    }
    .header__cta {
        padding: 8px 14px;
        font-size: 13px;
    }
    .hero {
        padding: 60px 0 80px;
    }
    .hero__inner {
        grid-template-columns: 1fr;
        gap: 40px;
    }
    .hero__visual {
        order: -1;
    }
    .hero__card {
        transform: rotate(0);
    }
    .section {
        padding: 60px 0;
    }
    .section__head {
        margin-bottom: 40px;
    }
    .price-grid {
        grid-template-columns: 1fr;
    }
    .portfolio {
        grid-template-columns: 1fr 1fr;
    }
    .contacts {
        grid-template-columns: 1fr;
    }
    .footer__inner {
        flex-direction: column;
        text-align: center;
    }
    .footer__info {
        flex-direction: column;
        gap: 12px;
    }

    .modal {
        margin: 10px;
        max-height: 95vh;
    }
    .modal__header {
        padding: 20px;
    }
    .modal__body {
        padding: 20px;
    }
    .calc-item__row {
        flex-direction: column;
        align-items: stretch;
    }
    .calc-item__price {
        text-align: center;
    }
}

@media (max-width: 480px) {
    .features {
        grid-template-columns: 1fr;
    }
    .portfolio {
        grid-template-columns: 1fr;
    }
    .hero__actions {
        flex-direction: column;
        align-items: stretch;
    }
    .btn {
        justify-content: center;
    }
    .price-item {
        flex-direction: column;
        gap: 6px;
    }
    .price-item__cost {
        text-align: left;
    }
    .hero__title {
        font-size: 32px;
    }
    .section__title {
        font-size: 26px;
    }
}
</style>
