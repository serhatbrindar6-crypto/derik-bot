#!/usr/bin/env python3
"""
╔══════════════════════════════════════════════════════════╗
║  DERIK PLATFORM — Backend v2.0                          ║
║  Stack : python-telegram-bot v21 + asyncpg + FastAPI    ║
║  Roles : customer | driver_car | driver_moto |           ║
║          vendor | admin                                  ║
╚══════════════════════════════════════════════════════════╝
"""

import asyncio
import logging
import os
import json
from typing import Optional

import asyncpg
from dotenv import load_dotenv
from telegram import (
    Bot, InlineKeyboardButton, InlineKeyboardMarkup,
    KeyboardButton, ReplyKeyboardMarkup, ReplyKeyboardRemove, Update,
)
from telegram.ext import (
    Application, CallbackQueryHandler, CommandHandler,
    ConversationHandler, MessageHandler, filters,
    ContextTypes,
)

load_dotenv()

# ─────────────────────────────────────────────
#  CONFIG
# ─────────────────────────────────────────────
BOT_TOKEN  = os.getenv("BOT_TOKEN")
DB_URL     = os.getenv("DATABASE_URL")        # postgresql://user:pass@host/db
ADMIN_IDS  = [int(x) for x in os.getenv("ADMIN_IDS", "").split(",") if x]
RADIUS_KM  = float(os.getenv("MATCH_RADIUS_KM", "5"))

logging.basicConfig(
    format="%(asctime)s | %(levelname)s | %(name)s | %(message)s",
    level=logging.INFO,
)
logger = logging.getLogger(__name__)

# ─────────────────────────────────────────────
#  CONVERSATION STATES
# ─────────────────────────────────────────────
(
    MAIN, REGISTER_ROLE, REG_NAME, REG_PHONE, REG_VEHICLE,
    REG_PLATE, REG_VENDOR_NAME, REG_VENDOR_CAT,
    ORDER_LOCATION, ORDER_DROPOFF, ORDER_CONFIRM,
) = range(12)

# ─────────────────────────────────────────────
#  DATABASE POOL  (singleton)
# ─────────────────────────────────────────────
_pool: Optional[asyncpg.Pool] = None

async def get_pool() -> asyncpg.Pool:
    global _pool
    if _pool is None:
        _pool = await asyncpg.create_pool(DB_URL, min_size=2, max_size=10)
    return _pool

# ─────────────────────────────────────────────
#  DATA HELPERS
# ─────────────────────────────────────────────
async def get_user(telegram_id: int) -> Optional[asyncpg.Record]:
    pool = await get_pool()
    return await pool.fetchrow(
        "SELECT u.*, d.status AS driver_status, d.id AS driver_id "
        "FROM users u LEFT JOIN drivers d ON d.user_id = u.id "
        "WHERE u.telegram_id = $1", telegram_id
    )

async def create_user(telegram_id: int, full_name: str, role: str) -> asyncpg.Record:
    pool = await get_pool()
    return await pool.fetchrow(
        """INSERT INTO users (telegram_id, full_name, role)
           VALUES ($1, $2, $3)
           ON CONFLICT (telegram_id) DO UPDATE SET full_name=$2
           RETURNING *""",
        telegram_id, full_name, role
    )

async def update_driver_location(driver_id: str, lng: float, lat: float):
    pool = await get_pool()
    await pool.execute(
        """UPDATE drivers SET
             location  = ST_MakePoint($2,$3)::geography,
             last_seen = NOW()
           WHERE id = $1""",
        driver_id, lng, lat
    )

async def find_nearest_drivers(lng: float, lat: float, vehicle_type: str, radius_km: float = RADIUS_KM):
    pool = await get_pool()
    return await pool.fetch(
        "SELECT * FROM find_nearest_drivers($1,$2,$3::vehicle_type,$4)",
        lng, lat, vehicle_type, radius_km
    )

async def create_order(
    customer_id: str, order_type: str,
    pickup_lng: float, pickup_lat: float,
    dropoff_address: str,
    vendor_id: str = None,
) -> asyncpg.Record:
    pool = await get_pool()
    row = await pool.fetchrow(
        """INSERT INTO orders
             (customer_id, vendor_id, order_type,
              pickup_location, pickup_address, dropoff_address,
              total_amount)
           VALUES ($1,$2,$3::order_type,
                   ST_MakePoint($4,$5)::geography, 'موقع العميل', $6,
                   0)
           RETURNING *""",
        customer_id, vendor_id, order_type,
        pickup_lng, pickup_lat, dropoff_address
    )
    return row

async def update_order_status(order_id: str, status: str, changed_by_id: str = None):
    pool = await get_pool()
    await pool.execute(
        "UPDATE orders SET status=$2 WHERE id=$1", order_id, status
    )
    await pool.execute(
        """INSERT INTO order_status_log (order_id, status, changed_by)
           VALUES ($1, $2::order_status, $3)""",
        order_id, status, changed_by_id
    )

async def assign_driver_to_order(order_id: str, driver_id: str):
    pool = await get_pool()
    await pool.execute(
        "UPDATE orders SET driver_id=$2, status='driver_assigned' WHERE id=$1",
        order_id, driver_id
    )
    await pool.execute(
        "UPDATE drivers SET status='busy' WHERE id=$1", driver_id
    )

async def log_notification(user_id: str, telegram_id: int, message: str, payload: dict = None):
    pool = await get_pool()
    await pool.execute(
        """INSERT INTO notifications (user_id, telegram_id, message, payload, sent)
           VALUES ($1,$2,$3,$4,TRUE)""",
        user_id, telegram_id, message,
        json.dumps(payload) if payload else None
    )

# ─────────────────────────────────────────────
#  KEYBOARDS
# ─────────────────────────────────────────────
BACK   = "🔙 عودة"
CANCEL = "❌ إلغاء"

def kb_main(role: str = "customer") -> ReplyKeyboardMarkup:
    base = [
        ["🍽️ مطاعم",       "🚖 تكسي فوري"],
        ["🚛 نقل بضائع",    "💊 دواء"],
        ["💵 سعر الصرف",    "📢 إعلانات"],
    ]
    if role == "customer":
        base.append(["🤝 التسجيل كشريك"])
    elif role in ("driver_car", "driver_moto"):
        base = [["🟢 تفعيل / إيقاف"],["📦 طلباتي"],["📊 أرباحي"]]
    elif role == "vendor":
        base = [["🧾 طلبات واردة"],["📋 قائمتي"],["📊 إحصائياتي"]]
    elif role == "admin":
        base = [["👥 المستخدمون"],["📦 الطلبات"],["📊 الإحصائيات"],["🔒 حظر مستخدم"]]
    return ReplyKeyboardMarkup(base, resize_keyboard=True)

def kb_register_role() -> ReplyKeyboardMarkup:
    return ReplyKeyboardMarkup([
        ["🍽️ شريك مطعم"],
        ["🚗 سائق سيارة", "🏍️ سائق دراجة"],
        ["🚛 سائق شحن خفيف"],
        [CANCEL],
    ], resize_keyboard=True)

def kb_driver_order(order_id: str) -> InlineKeyboardMarkup:
    return InlineKeyboardMarkup([[
        InlineKeyboardButton("✅ قبول",   callback_data=f"accept:{order_id}"),
        InlineKeyboardButton("❌ رفض",    callback_data=f"reject:{order_id}"),
    ]])

def kb_order_progress(order_id: str, next_status: str, label: str) -> InlineKeyboardMarkup:
    return InlineKeyboardMarkup([[
        InlineKeyboardButton(label, callback_data=f"progress:{order_id}:{next_status}"),
    ]])

# ─────────────────────────────────────────────
#  MATCHING ENGINE
# ─────────────────────────────────────────────
async def dispatch_order(bot: Bot, order: asyncpg.Record, vehicle_type: str):
    """
    Find nearest available drivers and broadcast the order request.
    First driver to accept wins.
    """
    drivers = await find_nearest_drivers(
        # PostGIS returns WKB; we stored as POINT(lng lat)
        order["pickup_location"].x if hasattr(order["pickup_location"], "x") else 0,
        order["pickup_location"].y if hasattr(order["pickup_location"], "y") else 0,
        vehicle_type,
    )

    if not drivers:
        return False  # no drivers available

    type_label = {
        "motorcycle": "🏍️ دراجة نارية",
        "car":        "🚗 سيارة",
        "cargo_van":  "🚛 شحن خفيف",
    }.get(vehicle_type, "🚗")

    msg = (
        f"🔔 *طلب جديد #{order['order_number']}*\n\n"
        f"النوع : {type_label}\n"
        f"العنوان : `{order['dropoff_address']}`\n\n"
        f"⏱ لديك 30 ثانية للقبول"
    )

    notified = 0
    for drv in drivers[:5]:   # notify up to 5 nearest
        try:
            await bot.send_message(
                chat_id=drv["telegram_id"],
                text=msg,
                parse_mode="Markdown",
                reply_markup=kb_driver_order(str(order["id"])),
            )
            notified += 1
        except Exception as e:
            logger.warning(f"Failed to notify driver {drv['telegram_id']}: {e}")

    return notified > 0


async def notify_customer(bot: Bot, customer_tg_id: int, message: str):
    try:
        await bot.send_message(chat_id=customer_tg_id, text=message, parse_mode="Markdown")
    except Exception as e:
        logger.warning(f"notify_customer error: {e}")


# ─────────────────────────────────────────────
#  /start
# ─────────────────────────────────────────────
async def cmd_start(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    tg_user = update.effective_user
    user    = await get_user(tg_user.id)

    if not user:
        await create_user(tg_user.id, tg_user.full_name, "customer")
        user = await get_user(tg_user.id)

    role = user["role"]
    await update.message.reply_text(
        f"👋 أهلاً *{tg_user.first_name}*!\n\n"
        f"🌟 منصة خدمات *ديريك* — {_role_label(role)}\n"
        "──────────────────\n"
        "اختر من القائمة 👇",
        parse_mode="Markdown",
        reply_markup=kb_main(role),
    )
    return MAIN

def _role_label(role: str) -> str:
    return {
        "customer":    "🧑 عميل",
        "driver_car":  "🚗 سائق سيارة",
        "driver_moto": "🏍️ سائق دراجة",
        "vendor":      "🍽️ شريك تجاري",
        "admin":       "⚙️ مدير النظام",
    }.get(role, "")

# ─────────────────────────────────────────────
#  MAIN MENU HANDLER
# ─────────────────────────────────────────────
async def handle_main(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    text = update.message.text
    user = await get_user(update.effective_user.id)
    role = user["role"] if user else "customer"

    # ── CUSTOMER FLOWS ──
    if text == "🤝 التسجيل كشريك":
        await update.message.reply_text(
            "✨ *التسجيل كشريك*\n\nاختر نوع الشراكة:",
            parse_mode="Markdown",
            reply_markup=kb_register_role(),
        )
        return REGISTER_ROLE

    if text in ("🚖 تكسي فوري", "🚛 نقل بضائع"):
        ctx.user_data["order_type"] = "taxi" if "تكسي" in text else "cargo"
        ctx.user_data["vehicle"]    = "car"  if "تكسي" in text else "cargo_van"
        await update.message.reply_text(
            "📍 أرسل *موقعك الحالي* (اضغط 📎 → Location):",
            parse_mode="Markdown",
            reply_markup=ReplyKeyboardMarkup(
                [[KeyboardButton("📍 مشاركة موقعي", request_location=True)], [CANCEL]],
                resize_keyboard=True,
            ),
        )
        return ORDER_LOCATION

    # ── DRIVER FLOWS ──
    if text == "🟢 تفعيل / إيقاف" and role in ("driver_car","driver_moto"):
        pool = await get_pool()
        drv  = await pool.fetchrow("SELECT * FROM drivers WHERE user_id=$1", user["id"])
        new_status = "offline" if drv["status"] == "available" else "available"
        await pool.execute("UPDATE drivers SET status=$1 WHERE id=$2", new_status, drv["id"])
        label = "🟢 أنت الآن *متاح*" if new_status == "available" else "🔴 أنت الآن *غير متاح*"
        await update.message.reply_text(label, parse_mode="Markdown", reply_markup=kb_main(role))
        return MAIN

    if text == "📊 أرباحي" and role in ("driver_car","driver_moto"):
        pool = await get_pool()
        drv  = await pool.fetchrow("SELECT id FROM drivers WHERE user_id=$1", user["id"])
        rows = await pool.fetchrow(
            "SELECT COALESCE(SUM(amount),0) AS total FROM earnings WHERE entity_id=$1", drv["id"]
        )
        await update.message.reply_text(
            f"💰 إجمالي أرباحك: *{rows['total']} ل.س*",
            parse_mode="Markdown",
        )
        return MAIN

    # ── VENDOR FLOWS ──
    if text == "🧾 طلبات واردة" and role == "vendor":
        pool = await get_pool()
        vendor = await pool.fetchrow("SELECT id FROM vendors WHERE user_id=$1", user["id"])
        orders = await pool.fetch(
            "SELECT * FROM orders WHERE vendor_id=$1 AND status='pending' ORDER BY created_at DESC LIMIT 10",
            vendor["id"]
        )
        if not orders:
            await update.message.reply_text("✅ لا توجد طلبات معلقة حالياً.")
        else:
            for o in orders:
                kb = InlineKeyboardMarkup([[
                    InlineKeyboardButton("✅ قبول",    callback_data=f"vendor_accept:{o['id']}"),
                    InlineKeyboardButton("❌ رفض",     callback_data=f"vendor_reject:{o['id']}"),
                ]])
                await update.message.reply_text(
                    f"🧾 *طلب #{o['order_number']}*\n"
                    f"العنوان: {o['dropoff_address']}\n"
                    f"المبلغ: {o['total_amount']} ل.س",
                    parse_mode="Markdown",
                    reply_markup=kb,
                )
        return MAIN

    # fallback
    await update.message.reply_text("اختر من القائمة 👇", reply_markup=kb_main(role))
    return MAIN

# ─────────────────────────────────────────────
#  REGISTRATION FLOW
# ─────────────────────────────────────────────
ROLE_MAP = {
    "🍽️ شريك مطعم":      "vendor",
    "🚗 سائق سيارة":      "driver_car",
    "🏍️ سائق دراجة":     "driver_moto",
    "🚛 سائق شحن خفيف":  "driver_car",   # uses cargo_van vehicle
}
VEHICLE_MAP = {
    "driver_car":  "car",
    "driver_moto": "motorcycle",
}

async def handle_register_role(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    text = update.message.text
    if text == CANCEL:
        await update.message.reply_text("تم الإلغاء.", reply_markup=kb_main("customer"))
        return MAIN

    role = ROLE_MAP.get(text)
    if not role:
        await update.message.reply_text("اختر من القائمة.")
        return REGISTER_ROLE

    ctx.user_data["new_role"]    = role
    ctx.user_data["vehicle_type"] = "cargo_van" if "شحن" in text else VEHICLE_MAP.get(role, "car")

    if role == "vendor":
        await update.message.reply_text("📝 اكتب *اسم المطعم / المحل*:", parse_mode="Markdown",
                                        reply_markup=ReplyKeyboardRemove())
        return REG_VENDOR_NAME
    else:
        await update.message.reply_text("📝 اكتب *اسمك الكامل*:", parse_mode="Markdown",
                                        reply_markup=ReplyKeyboardRemove())
        return REG_NAME

async def handle_reg_name(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["reg_name"] = update.message.text
    await update.message.reply_text("📱 اكتب *رقم هاتفك*:", parse_mode="Markdown")
    return REG_PHONE

async def handle_reg_phone(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["reg_phone"] = update.message.text
    await update.message.reply_text("🚗 اكتب *موديل السيارة/الدراجة*:", parse_mode="Markdown")
    return REG_VEHICLE

async def handle_reg_vehicle(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["vehicle_model"] = update.message.text
    await update.message.reply_text("🔢 اكتب *رقم لوحة المركبة*:", parse_mode="Markdown")
    return REG_PLATE

async def handle_reg_plate(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    pool   = await get_pool()
    tg_id  = update.effective_user.id
    user   = await get_user(tg_id)
    d = ctx.user_data

    # Update user role
    await pool.execute(
        "UPDATE users SET role=$1, phone=$2 WHERE telegram_id=$3",
        d["new_role"], d.get("reg_phone"), tg_id
    )

    # Insert driver record (pending verification)
    await pool.execute(
        """INSERT INTO drivers (user_id, vehicle_type, vehicle_plate, vehicle_model, is_verified)
           VALUES ($1, $2::vehicle_type, $3, $4, FALSE)
           ON CONFLICT (user_id) DO UPDATE SET vehicle_plate=$3, vehicle_model=$4""",
        user["id"], d["vehicle_type"], update.message.text, d.get("vehicle_model","")
    )

    # Notify admins
    for admin_id in ADMIN_IDS:
        try:
            bot = ctx.application.bot
            kb  = InlineKeyboardMarkup([[
                InlineKeyboardButton("✅ تفعيل",  callback_data=f"verify_driver:{user['id']}:approve"),
                InlineKeyboardButton("❌ رفض",    callback_data=f"verify_driver:{user['id']}:reject"),
            ]])
            await bot.send_message(
                admin_id,
                f"🆕 طلب تسجيل سائق جديد\n"
                f"الاسم: {d.get('reg_name')}\n"
                f"الهاتف: {d.get('reg_phone')}\n"
                f"المركبة: {d.get('vehicle_model')} — {update.message.text}\n"
                f"النوع: {d['vehicle_type']}",
                reply_markup=kb,
            )
        except Exception:
            pass

    await update.message.reply_text(
        "✅ *تم إرسال طلبك بنجاح!*\n\n"
        "سيتم مراجعة وثائقك وتفعيل حسابك خلال 24 ساعة.",
        parse_mode="Markdown",
        reply_markup=kb_main("customer"),
    )
    ctx.user_data.clear()
    return MAIN

async def handle_reg_vendor_name(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["vendor_name"] = update.message.text
    await update.message.reply_text("🗂️ اكتب *نوع النشاط* (مثال: مطعم، صيدلية، بقالة):", parse_mode="Markdown")
    return REG_VENDOR_CAT

async def handle_reg_vendor_cat(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    pool  = await get_pool()
    tg_id = update.effective_user.id
    user  = await get_user(tg_id)
    d     = ctx.user_data

    await pool.execute("UPDATE users SET role='vendor' WHERE telegram_id=$1", tg_id)
    await pool.execute(
        """INSERT INTO vendors (user_id, name, category)
           VALUES ($1,$2,$3)
           ON CONFLICT (user_id) DO UPDATE SET name=$2, category=$3""",
        user["id"], d["vendor_name"], update.message.text
    )
    await update.message.reply_text(
        "✅ *تم تسجيلك كشريك تجاري!*\n\nيمكنك الآن إدارة قائمتك وطلباتك.",
        parse_mode="Markdown",
        reply_markup=kb_main("vendor"),
    )
    ctx.user_data.clear()
    return MAIN

# ─────────────────────────────────────────────
#  ORDER FLOW  (location → dropoff → confirm)
# ─────────────────────────────────────────────
async def handle_order_location(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    if update.message.location:
        loc = update.message.location
        ctx.user_data["pickup_lng"] = loc.longitude
        ctx.user_data["pickup_lat"] = loc.latitude
        await update.message.reply_text(
            "✅ تم استلام موقعك.\n\n📝 اكتب *عنوان التوصيل* (مثال: شارع الوحدة أمام البنك):",
            parse_mode="Markdown",
            reply_markup=ReplyKeyboardMarkup([[CANCEL]], resize_keyboard=True),
        )
        return ORDER_DROPOFF
    await update.message.reply_text("⚠️ الرجاء مشاركة موقعك بالضغط على زر 📍")
    return ORDER_LOCATION

async def handle_order_dropoff(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    if update.message.text == CANCEL:
        user = await get_user(update.effective_user.id)
        await update.message.reply_text("❌ تم الإلغاء.", reply_markup=kb_main(user["role"]))
        return MAIN

    ctx.user_data["dropoff_address"] = update.message.text
    order_type = ctx.user_data.get("order_type", "taxi")
    label = "تكسي فوري 🚖" if order_type == "taxi" else "نقل بضائع خفيف 🚛"

    kb = InlineKeyboardMarkup([[
        InlineKeyboardButton("✅ تأكيد الطلب",    callback_data="order_confirm"),
        InlineKeyboardButton("❌ إلغاء",           callback_data="order_cancel"),
    ]])
    await update.message.reply_text(
        f"📋 *ملخص الطلب*\n\n"
        f"النوع: {label}\n"
        f"التوصيل إلى: {ctx.user_data['dropoff_address']}\n\n"
        f"هل تريد تأكيد الطلب؟",
        parse_mode="Markdown",
        reply_markup=kb,
    )
    return ORDER_CONFIRM

# ─────────────────────────────────────────────
#  INLINE BUTTON CALLBACKS
# ─────────────────────────────────────────────
async def handle_callbacks(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    query = update.callback_query
    await query.answer()
    data  = query.data
    tg_id = update.effective_user.id
    user  = await get_user(tg_id)
    pool  = await get_pool()
    bot   = ctx.application.bot

    # ── ORDER CONFIRM ──
    if data == "order_confirm":
        d = ctx.user_data
        order = await create_order(
            customer_id    = str(user["id"]),
            order_type     = d.get("order_type","taxi"),
            pickup_lng     = d.get("pickup_lng", 0),
            pickup_lat     = d.get("pickup_lat", 0),
            dropoff_address= d.get("dropoff_address",""),
        )
        ctx.user_data["current_order_id"] = str(order["id"])

        dispatched = await dispatch_order(bot, order, d.get("vehicle","car"))
        if dispatched:
            await query.edit_message_text(
                f"✅ *تم إرسال طلبك #{order['order_number']}*\n\n"
                "🔍 جاري البحث عن أقرب سائق...\n"
                "سيصلك إشعار عند قبول الطلب.",
                parse_mode="Markdown",
            )
        else:
            await query.edit_message_text(
                "⚠️ لا يوجد سائق متاح حالياً في منطقتك.\nحاول مرة أخرى بعد قليل."
            )
        ctx.user_data.clear()

    elif data == "order_cancel":
        await query.edit_message_text("❌ تم إلغاء الطلب.")

    # ── DRIVER ACCEPT/REJECT ──
    elif data.startswith("accept:"):
        order_id = data.split(":")[1]
        order = await pool.fetchrow("SELECT * FROM orders WHERE id=$1", order_id)
        if not order or order["status"] != "pending":
            await query.edit_message_text("⚠️ هذا الطلب لم يعد متاحاً.")
            return

        drv = await pool.fetchrow("SELECT * FROM drivers WHERE user_id=$1", user["id"])
        await assign_driver_to_order(order_id, str(drv["id"]))

        # Notify customer
        customer = await pool.fetchrow("SELECT * FROM users WHERE id=$1", order["customer_id"])
        await notify_customer(
            bot, customer["telegram_id"],
            f"🚗 *تم قبول طلبك #{order['order_number']}*\n\n"
            f"السائق في الطريق إليك!\n"
            f"يمكنك متابعة التحديثات هنا."
        )

        kb = kb_order_progress(order_id, "pickup", "📍 وصلت لموقع العميل")
        await query.edit_message_text(
            f"✅ *قبلت الطلب #{order['order_number']}*\n\n"
            f"التوصيل إلى: {order['dropoff_address']}",
            parse_mode="Markdown",
            reply_markup=kb,
        )

    elif data.startswith("reject:"):
        order_id = data.split(":")[1]
        await query.edit_message_text("✅ تم رفض الطلب.")

    # ── ORDER PROGRESS ──
    elif data.startswith("progress:"):
        _, order_id, next_status = data.split(":")
        order = await pool.fetchrow("SELECT * FROM orders WHERE id=$1", order_id)
        customer = await pool.fetchrow("SELECT * FROM users WHERE id=$1", order["customer_id"])

        await update_order_status(order_id, next_status, str(user["id"]))

        status_messages = {
            "pickup":     ("📍 السائق وصل لموقعك", "📍 وصلت لموقع العميل"),
            "on_the_way": ("🚗 السائق في الطريق إليك", "🚗 جاري التوصيل"),
            "delivered":  ("✅ تم التسليم بنجاح!", None),
        }
        customer_msg, driver_confirm = status_messages.get(next_status, ("تحديث الطلب","تم"))

        await notify_customer(
            bot, customer["telegram_id"],
            f"📦 *تحديث طلبك #{order['order_number']}*\n\n{customer_msg}"
        )

        if next_status == "delivered":
            await pool.execute("UPDATE drivers SET status='available' WHERE user_id=$1", user["id"])
            await query.edit_message_text(
                f"✅ *تم تسليم الطلب #{order['order_number']}* بنجاح!\n\nشكراً على جهدك 🙏",
                parse_mode="Markdown",
            )
        else:
            progress_map = {
                "pickup": ("on_the_way", "🚗 بدأت التوصيل"),
                "on_the_way": ("delivered", "✅ تم التسليم"),
            }
            if next_status in progress_map:
                ns, lbl = progress_map[next_status]
                await query.edit_message_text(
                    f"✅ {driver_confirm}",
                    reply_markup=kb_order_progress(order_id, ns, lbl),
                )

    # ── ADMIN: VERIFY DRIVER ──
    elif data.startswith("verify_driver:"):
        _, uid, action = data.split(":")
        if action == "approve":
            await pool.execute("UPDATE drivers SET is_verified=TRUE WHERE user_id=$1::uuid", uid)
            drv_user = await pool.fetchrow("SELECT * FROM users WHERE id=$1::uuid", uid)
            await notify_customer(
                bot, drv_user["telegram_id"],
                "✅ *تم تفعيل حسابك كسائق!*\n\nيمكنك الآن تفعيل حالتك واستقبال الطلبات."
            )
            await query.edit_message_text("✅ تم تفعيل حساب السائق.")
        else:
            await query.edit_message_text("❌ تم رفض طلب السائق.")

    # ── VENDOR ACCEPT/REJECT ──
    elif data.startswith("vendor_accept:"):
        order_id = data.split(":")[1]
        await update_order_status(order_id, "preparing")
        order = await pool.fetchrow("SELECT * FROM orders WHERE id=$1::uuid", order_id)
        customer = await pool.fetchrow("SELECT * FROM users WHERE id=$1", order["customer_id"])
        await notify_customer(
            bot, customer["telegram_id"],
            f"👨‍🍳 *طلبك #{order['order_number']} قيد التحضير*\n\nسيتم إرساله معك قريباً!"
        )
        # Dispatch motorcycle driver for food delivery
        await dispatch_order(bot, order, "motorcycle")
        await query.edit_message_text(f"✅ تم قبول الطلب #{order['order_number']} وإرسال سائق دراجة.")

    elif data.startswith("vendor_reject:"):
        order_id = data.split(":")[1]
        await update_order_status(order_id, "cancelled")
        await query.edit_message_text("❌ تم رفض الطلب.")


# ─────────────────────────────────────────────
#  ORDER CONFIRM CALLBACKS  (for ConversationHandler)
# ─────────────────────────────────────────────
async def handle_order_confirm(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    query = update.callback_query
    await query.answer()
    tg_id = update.effective_user.id
    user  = await get_user(tg_id)
    pool  = await get_pool()
    bot   = ctx.application.bot
    d     = ctx.user_data.get  # pre-read ctx.user_data

    d = ctx.user_data
    order = await create_order(
        customer_id     = str(user["id"]),
        order_type      = d.get("order_type","taxi"),
        pickup_lng      = d.get("pickup_lng", 0),
        pickup_lat      = d.get("pickup_lat", 0),
        dropoff_address = d.get("dropoff_address",""),
    )
    ctx.user_data["current_order_id"] = str(order["id"])

    dispatched = await dispatch_order(bot, order, d.get("vehicle","car"))
    if dispatched:
        await query.edit_message_text(
            f"✅ *تم إرسال طلبك #{order['order_number']}*\n\n"
            "🔍 جاري البحث عن أقرب سائق...\n"
            "سيصلك إشعار عند قبول الطلب.",
            parse_mode="Markdown",
        )
    else:
        await query.edit_message_text(
            "⚠️ لا يوجد سائق متاح حالياً في منطقتك.\nحاول مرة أخرى بعد قليل."
        )
    ctx.user_data.clear()
    user_refresh = await get_user(tg_id)
    role = user_refresh["role"] if user_refresh else "customer"
    await ctx.application.bot.send_message(
        chat_id=tg_id,
        text="اختر من القائمة 👇",
        reply_markup=kb_main(role),
    )
    return MAIN

async def handle_order_cancel(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    query = update.callback_query
    await query.answer()
    await query.edit_message_text("❌ تم إلغاء الطلب.")
    ctx.user_data.clear()
    user = await get_user(update.effective_user.id)
    role = user["role"] if user else "customer"
    await ctx.application.bot.send_message(
        chat_id=update.effective_user.id,
        text="اختر من القائمة 👇",
        reply_markup=kb_main(role),
    )
    return MAIN

# ─────────────────────────────────────────────
#  CANCEL COMMAND
# ─────────────────────────────────────────────
async def cmd_cancel(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    user = await get_user(update.effective_user.id)
    role = user["role"] if user else "customer"
    ctx.user_data.clear()
    await update.message.reply_text(
        "❌ تم إلغاء العملية.", reply_markup=kb_main(role)
    )
    return MAIN

# ─────────────────────────────────────────────
#  ERROR HANDLER
# ─────────────────────────────────────────────
async def error_handler(update: object, ctx: ContextTypes.DEFAULT_TYPE):
    logger.error("Error:", exc_info=ctx.error)

# ─────────────────────────────────────────────
#  MAIN
# ─────────────────────────────────────────────
def main():
    app = Application.builder().token(BOT_TOKEN).build()

    txt = filters.TEXT & ~filters.COMMAND
    loc = filters.LOCATION

    conv = ConversationHandler(
        entry_points=[CommandHandler("start", cmd_start)],
        states={
            MAIN:           [MessageHandler(txt, handle_main)],
            REGISTER_ROLE:  [MessageHandler(txt, handle_register_role)],
            REG_NAME:       [MessageHandler(txt, handle_reg_name)],
            REG_PHONE:      [MessageHandler(txt, handle_reg_phone)],
            REG_VEHICLE:    [MessageHandler(txt, handle_reg_vehicle)],
            REG_PLATE:      [MessageHandler(txt, handle_reg_plate)],
            REG_VENDOR_NAME:[MessageHandler(txt, handle_reg_vendor_name)],
            REG_VENDOR_CAT: [MessageHandler(txt, handle_reg_vendor_cat)],
            ORDER_LOCATION: [MessageHandler(loc, handle_order_location),
                             MessageHandler(txt, handle_order_location)],
            ORDER_DROPOFF:  [MessageHandler(txt, handle_order_dropoff)],
            ORDER_CONFIRM:  [
                CallbackQueryHandler(handle_order_confirm, pattern='^order_confirm$'),
                CallbackQueryHandler(handle_order_cancel, pattern='^order_cancel$'),
                MessageHandler(txt, handle_main),
            ],
        },
        fallbacks=[CommandHandler("cancel", cmd_cancel)],
        allow_reentry=True,
    )

    app.add_handler(conv)
    app.add_handler(CallbackQueryHandler(handle_callbacks))
    app.add_error_handler(error_handler)

    logger.info("🚀 Derik Platform Bot running...")
    app.run_polling(allowed_updates=Update.ALL_TYPES)


if __name__ == "__main__":
    main()