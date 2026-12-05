-- Merge Shop v0.2.5
-- Build classic-20261005.6: v0.1.2 UI + Home profile card with avatar preview + draggable restore button + merge/Smart/Obby/Stats fixes (see VERIFICATION.txt)

local Services = {
    Players = game:GetService("Players"),
    TweenService = game:GetService("TweenService"),
    UserInputService = game:GetService("UserInputService"),
    RunService = game:GetService("RunService"),
    MarketplaceService = game:GetService("MarketplaceService"),
    GroupService = game:GetService("GroupService"),
    TeleportService = game:GetService("TeleportService"),
    HttpService = game:GetService("HttpService"),
    LocalizationService = game:GetService("LocalizationService"),
    GuiService = game:GetService("GuiService"),
    CoreGui = game:GetService("CoreGui"),
    ReplicatedStorage = game:GetService("ReplicatedStorage"),
    Workspace = game:GetService("Workspace"),
}

local player = Services.Players.LocalPlayer
local PlayerGui = player and player:FindFirstChildOfClass("PlayerGui")
local unpackArgs = table.unpack or unpack
local RUN_ID = tostring(os.clock()) .. ":" .. tostring(math.random(1, 1000000000))

pcall(function()
    if _G then
        for _, shutdownName in ipairs({ "MergeShopShutdown", "DevToolsPanelShutdown" }) do
            local oldShutdown = _G[shutdownName]
            if type(oldShutdown) == "function" then
                oldShutdown("restart")
            end
        end
    end
end)

local SCRIPT_NAME = "Merge Shop"
local SCRIPT_VERSION = "v0.2.5"
local GUI_NAME = "MergeShop"
local LEGACY_GUI_NAME = "DevToolsPanel"
local CONFIG_FILE = "MergeShop_Settings.json"
local LEGACY_CONFIG_FILE = "DevToolsPanel_Settings.json"
local DEFAULT_FONT_NAME = "GothamMedium"
local DEFAULT_FONT_SIZE = 11

-- Slightly narrower shell: 576 is the smallest width that still keeps every
-- label untruncated (Merchant rows, dropdown triggers, Stats, Info modal) with
-- an uncompressed 120 px sidebar. Height is unchanged.
local WIN_W = 576
local WIN_H = 380
-- Slim titlebar: just enough for the three 9 px dots plus breathing room.
local TITLEBAR_H = Services.UserInputService.TouchEnabled and 36 or 21
local MARGIN = 8
local TOP_MARGIN = 2
local GAP = 6
local SIDE_EXP = 120
local ICON_RAIL_WIDTH = 32
local ITEM_H = 24
local MAX_DD_H = 132

local function rgb(r, g, b)
    return Color3.fromRGB(r, g, b)
end
local function clone(t)
    local c = {}
    for k, v in pairs(t) do
        c[k] = v
    end
    return c
end
local function indexOf(list, value)
    for i, v in ipairs(list) do
        if v == value then
            return i
        end
    end
    return 1
end

-- GuiObject.AbsolutePosition uses the inset-adjusted GUI origin even when
-- IgnoreGuiInset is true (the ScreenGui itself may start at negative inset).
-- Apply this conversion once; UIScale is already present in AbsoluteSize.
local function guiPointerPosition(position)
    local inset = Services.GuiService:GetGuiInset()
    return Vector2.new(position.X - inset.X, position.Y - inset.Y)
end
local function adjustedMousePosition()
    return guiPointerPosition(Services.UserInputService:GetMouseLocation())
end

local FONT_LIST = {
    "GothamMedium",
    "GothamBold",
    "Gotham",
    "GothamBlack",
    "Arial",
    "ArialBold",
    "SourceSans",
    "SourceSansBold",
    "SourceSansLight",
    "SourceSansItalic",
    "SourceSansSemibold",
    "SourceSansPro",
    "SourceSansProBold",
    "BuilderSans",
    "BuilderSansMedium",
    "BuilderSansLight",
    "BuilderSansBold",
    "BuilderSansExtraBold",
    "Roboto",
    "RobotoCondensed",
    "RobotoMono",
    "Antique",
    "Arcade",
    "Bangers",
    "Bodoni",
    "BodoniBlack",
    "Cartoon",
    "Code",
    "Creepster",
    "DenkOne",
    "Fondamento",
    "FredokaOne",
    "Garamond",
    "GrenzeGotisch",
    "Highway",
    "IndieFlower",
    "JosefinSans",
    "JosefinSansBold",
    "Jura",
    "JuraBold",
    "Kalam",
    "KalamBold",
    "Lato",
    "LatoBold",
    "Legacy",
    "LuckiestGuy",
    "Merriweather",
    "MerriweatherBold",
    "Michroma",
    "Nunito",
    "NunitoBold",
    "Oswald",
    "OswaldBold",
    "PatrickHand",
    "PermanentMarker",
    "PressStart2P",
    "Raleway",
    "RalewayBold",
    "Sarpanch",
    "SciFi",
    "SpecialElite",
    "TitilliumWeb",
    "TitilliumWebBold",
    "Ubuntu",
    "UbuntuBold",
    "Zekton",
    "AmaticSC",
}

do
    local seen, out = {}, {}
    for _, f in ipairs(FONT_LIST) do
        if not seen[f] then
            seen[f] = true
            out[#out + 1] = f
        end
    end
    FONT_LIST = out
end

local function fontIndex(name)
    for i, f in ipairs(FONT_LIST) do
        if f == name then
            return i
        end
    end
    return 1
end

local function resolveFont(name, stronger)
    name = tostring(name or DEFAULT_FONT_NAME)
    local candidates = { name }
    if stronger and not (name:find("Bold", 1, true)
        or name:find("Black", 1, true)) then
        local family = name:gsub("ExtraBold$", ""):gsub("Semibold$", "")
            :gsub("Medium$", ""):gsub("Light$", ""):gsub("Italic$", "")
        candidates = { family .. "Bold", family .. "Black", name }
    end
    for _, candidate in ipairs(candidates) do
        local ok, enumFont = pcall(function() return Enum.Font[candidate] end)
        if ok and enumFont then return enumFont end
    end
    return Enum.Font[DEFAULT_FONT_NAME] or Enum.Font.GothamMedium
end

local function theme(name, bg, panel, hover, inner, border, text, sub, accent, accentText)
    -- Perceived background luminance decides the neutral outline family. The
    -- dropdown outline is deliberately NOT derived from the accent: it stays
    -- black/near-black on dark palettes and anthracite on light ones so the
    -- expanded menu keeps one single, stable, non-tinted border in every theme.
    local bgLuminance = (bg.R * 0.299) + (bg.G * 0.587) + (bg.B * 0.114)
    local lightSurface = bgLuminance > 0.5
    return {
        name = name,
        lightSurface = lightSurface,
        colors = {
            lightSurface = lightSurface,
            bg = bg,
            panel = panel,
            panelHover = hover,
            panelInner = inner,
            border = border,
            text = text,
            textSub = sub,
            statLabel = text:Lerp(sub, 0.25),
            statValue = text,
            statSection = text:Lerp(sub, 0.12),
            accent = accent,
            accentText = accentText,
            -- Dropdown, list and quantity outlines all use the palette's own
            -- `border` at a moderate transparency, so there is no separate
            -- near-black outline colour to keep in sync any more.
            -- Hover fill inside an expanded menu: mostly panelHover with only a
            -- hint of accent, so it reads while the pointer is there and leaves
            -- nothing behind. The selected option has NO fill at all.
            optionHover = hover:Lerp(accent, lightSurface and 0.16 or 0.20),
            optionHoverText = text,
            optionSelectedText = accent,
            -- OFF-state toggle knob follows textSub so it remains visible on
            -- panelHover in both light and dark palettes.
            knob = sub,
            tlRed = rgb(255, 95, 86),
            tlYellow = rgb(255, 189, 46),
            tlGreen = rgb(40, 200, 64),
        },
    }
end

local THEMES = {
    theme(
        "Dark",
        rgb(8, 10, 15),
        rgb(15, 18, 26),
        rgb(26, 31, 44),
        rgb(20, 24, 34),
        rgb(58, 67, 88),
        rgb(238, 242, 248),
        rgb(150, 160, 178),
        rgb(125, 155, 255),
        rgb(0, 0, 0)
    ),
    theme(
        "Light",
        rgb(242, 244, 248),
        rgb(255, 255, 255),
        rgb(232, 236, 244),
        rgb(248, 250, 253),
        rgb(198, 205, 218),
        rgb(32, 36, 45),
        rgb(90, 98, 113),
        rgb(55, 98, 211),
        rgb(255, 255, 255)
    ),
    theme(
        "Noir",
        rgb(0, 0, 0),
        rgb(8, 8, 8),
        rgb(26, 26, 26),
        rgb(14, 14, 14),
        rgb(65, 65, 65),
        rgb(250, 250, 250),
        rgb(175, 175, 175),
        rgb(240, 240, 240),
        rgb(0, 0, 0)
    ),
    theme(
        "Violet",
        rgb(14, 18, 60),
        rgb(25, 35, 92),
        rgb(41, 53, 128),
        rgb(31, 43, 108),
        rgb(101, 107, 178),
        rgb(243, 243, 255),
        rgb(180, 185, 236),
        rgb(159, 177, 255),
        rgb(0, 0, 0)
    ),
    theme(
        "Amethyst",
        rgb(36, 16, 40),
        rgb(60, 28, 66),
        rgb(88, 44, 96),
        rgb(72, 34, 80),
        rgb(150, 80, 160),
        rgb(252, 238, 255),
        rgb(210, 170, 220),
        rgb(239, 131, 239),
        rgb(0, 0, 0)
    ),
    theme(
        "Pearl",
        rgb(214, 218, 223),
        rgb(236, 240, 245),
        rgb(193, 202, 216),
        rgb(225, 230, 239),
        rgb(122, 139, 163),
        rgb(29, 38, 53),
        rgb(68, 82, 106),
        rgb(51, 71, 119),
        rgb(255, 255, 255)
    ),
    theme(
        "Rose",
        rgb(38, 18, 28),
        rgb(66, 30, 48),
        rgb(98, 46, 70),
        rgb(80, 38, 58),
        rgb(160, 78, 110),
        rgb(255, 238, 246),
        rgb(220, 165, 190),
        rgb(255, 139, 178),
        rgb(0, 0, 0)
    ),
    theme(
        "Cyber Neon",
        rgb(4, 22, 28),
        rgb(7, 40, 47),
        rgb(12, 60, 65),
        rgb(9, 49, 55),
        rgb(46, 113, 121),
        rgb(225, 255, 253),
        rgb(125, 210, 200),
        rgb(255, 108, 200),
        rgb(0, 0, 0)
    ),
    theme(
        "Sunset",
        rgb(68, 28, 15),
        rgb(104, 45, 23),
        rgb(139, 65, 29),
        rgb(116, 50, 25),
        rgb(195, 110, 55),
        rgb(255, 244, 220),
        rgb(243, 198, 141),
        rgb(255, 202, 91),
        rgb(0, 0, 0)
    ),
    theme(
        "Crimson",
        rgb(20, 4, 6),
        rgb(38, 8, 12),
        rgb(60, 14, 20),
        rgb(48, 10, 16),
        rgb(130, 40, 48),
        rgb(255, 235, 235),
        rgb(205, 140, 145),
        rgb(255, 45, 70),
        rgb(0, 0, 0)
    ),
    theme(
        "Royal Purple",
        rgb(20, 10, 36),
        rgb(34, 18, 58),
        rgb(52, 30, 86),
        rgb(42, 24, 70),
        rgb(96, 70, 140),
        rgb(244, 236, 255),
        rgb(178, 160, 210),
        rgb(255, 200, 90),
        rgb(0, 0, 0)
    ),
    theme(
        "Candy",
        rgb(243, 150, 207),
        rgb(255, 187, 231),
        rgb(227, 130, 190),
        rgb(247, 165, 218),
        rgb(176, 82, 139),
        rgb(55, 15, 51),
        rgb(87, 31, 70),
        rgb(105, 0, 63),
        rgb(255, 255, 255)
    ),
    theme(
        "Flamingo",
        rgb(243, 156, 143),
        rgb(255, 198, 184),
        rgb(230, 139, 125),
        rgb(249, 179, 162),
        rgb(172, 86, 74),
        rgb(61, 22, 18),
        rgb(92, 40, 33),
        rgb(106, 23, 26),
        rgb(255, 255, 255)
    ),
    theme(
        "Lilac",
        rgb(218, 194, 245),
        rgb(235, 215, 255),
        rgb(201, 170, 235),
        rgb(225, 201, 250),
        rgb(151, 113, 180),
        rgb(40, 22, 62),
        rgb(86, 58, 106),
        rgb(95, 38, 142),
        rgb(255, 255, 255)
    ),
    theme(
        "Obsidian Gold",
        rgb(7, 7, 9),
        rgb(16, 16, 19),
        rgb(31, 28, 20),
        rgb(23, 22, 24),
        rgb(91, 77, 45),
        rgb(244, 239, 226),
        rgb(177, 165, 138),
        rgb(214, 170, 70),
        rgb(0, 0, 0)
    ),
    theme(
        "Carbon Orange",
        rgb(27, 31, 33),
        rgb(40, 48, 52),
        rgb(65, 69, 66),
        rgb(49, 56, 58),
        rgb(114, 103, 90),
        rgb(255, 246, 232),
        rgb(193, 180, 164),
        rgb(255, 156, 89),
        rgb(0, 0, 0)
    ),
    theme(
        "Mono Steel",
        rgb(60, 65, 71),
        rgb(78, 85, 92),
        rgb(102, 111, 119),
        rgb(88, 96, 104),
        rgb(149, 160, 169),
        rgb(250, 250, 250),
        rgb(239, 242, 244),
        rgb(229, 243, 249),
        rgb(0, 0, 0)
    ),
    theme(
        "Ivory Gold",
        rgb(233, 228, 179),
        rgb(249, 247, 213),
        rgb(212, 207, 147),
        rgb(238, 234, 185),
        rgb(165, 156, 79),
        rgb(48, 43, 10),
        rgb(89, 81, 31),
        rgb(92, 86, 11),
        rgb(255, 255, 255)
    ),
    theme(
        "Porcelain Red",
        rgb(231, 235, 238),
        rgb(243, 248, 250),
        rgb(213, 222, 226),
        rgb(230, 239, 242),
        rgb(157, 175, 182),
        rgb(31, 40, 44),
        rgb(78, 94, 101),
        rgb(174, 30, 42),
        rgb(255, 255, 255)
    ),
    theme(
        "Peach Glass",
        rgb(247, 203, 166),
        rgb(255, 225, 199),
        rgb(228, 178, 136),
        rgb(252, 214, 180),
        rgb(183, 128, 86),
        rgb(64, 35, 17),
        rgb(100, 57, 30),
        rgb(117, 48, 13),
        rgb(255, 255, 255)
    ),
    -- Ten separate identities. Every one of them moves background, panel, row,
    -- hover, border, text and sub text together, so two themes are never the
    -- same shell with a different accent.
    theme(
        "Midnight Blue",
        rgb(4, 6, 14),
        rgb(9, 17, 38),
        rgb(19, 38, 72),
        rgb(13, 26, 54),
        rgb(46, 86, 140),
        rgb(228, 241, 255),
        rgb(140, 170, 204),
        rgb(34, 211, 238),
        rgb(0, 0, 0)
    ),
    theme(
        "Forest Moss",
        rgb(9, 20, 13),
        rgb(17, 36, 23),
        rgb(38, 62, 32),
        rgb(24, 47, 28),
        rgb(84, 116, 63),
        rgb(238, 240, 214),
        rgb(163, 182, 140),
        rgb(154, 190, 74),
        rgb(0, 0, 0)
    ),
    theme(
        "Burgundy Cream",
        rgb(60, 18, 29),
        rgb(91, 33, 48),
        rgb(126, 48, 66),
        rgb(105, 40, 56),
        rgb(174, 102, 111),
        rgb(255, 247, 222),
        rgb(230, 184, 155),
        rgb(245, 205, 139),
        rgb(0, 0, 0)
    ),
    theme(
        "Graphite Amber",
        rgb(50, 44, 36),
        rgb(70, 62, 49),
        rgb(93, 82, 62),
        rgb(78, 70, 55),
        rgb(134, 119, 86),
        rgb(253, 248, 222),
        rgb(212, 198, 166),
        rgb(255, 192, 69),
        rgb(0, 0, 0)
    ),
    theme(
        "Black Ice",
        rgb(10, 23, 32),
        rgb(26, 47, 62),
        rgb(47, 77, 92),
        rgb(35, 60, 76),
        rgb(89, 139, 156),
        rgb(226, 250, 255),
        rgb(159, 211, 222),
        rgb(151, 234, 255),
        rgb(0, 0, 0)
    ),
    theme(
        "Sakura Milk",
        rgb(253, 246, 246),
        rgb(255, 252, 251),
        rgb(250, 226, 230),
        rgb(253, 240, 241),
        rgb(214, 176, 180),
        rgb(74, 48, 50),
        rgb(123, 90, 93),
        rgb(152, 75, 97),
        rgb(255, 255, 255)
    ),
    theme(
        "Desert Sand",
        rgb(192, 164, 120),
        rgb(225, 201, 163),
        rgb(195, 165, 121),
        rgb(211, 184, 143),
        rgb(143, 105, 63),
        rgb(52, 34, 15),
        rgb(73, 50, 25),
        rgb(100, 41, 17),
        rgb(255, 255, 255)
    ),
    theme(
        "Lavender Paper",
        rgb(244, 241, 250),
        rgb(253, 251, 255),
        rgb(230, 222, 246),
        rgb(248, 245, 253),
        rgb(184, 170, 212),
        rgb(52, 42, 72),
        rgb(99, 86, 123),
        rgb(107, 81, 151),
        rgb(255, 255, 255)
    ),
    theme(
        "Mint Porcelain",
        rgb(238, 248, 244),
        rgb(252, 255, 254),
        rgb(214, 240, 231),
        rgb(245, 252, 249),
        rgb(148, 192, 178),
        rgb(28, 58, 50),
        rgb(72, 106, 97),
        rgb(14, 109, 91),
        rgb(255, 255, 255)
    ),
    theme(
        "Retro Terminal",
        rgb(2, 9, 5),
        rgb(6, 18, 11),
        rgb(13, 38, 22),
        rgb(9, 27, 16),
        rgb(46, 110, 66),
        rgb(198, 246, 205),
        rgb(118, 172, 130),
        rgb(57, 255, 110),
        rgb(0, 0, 0)
    ),
}

function THEMES.indexOfName(name)
    for i, t in ipairs(THEMES) do
        if t.name == name then return i end
    end
    return nil
end

-- Compatibility only: the old 33-position list is needed when a legacy config
-- has themeIndex but no stable themeName. Removed colors are not instantiated.
local LEGACY_THEME_NAMES = {
    "Dark", "Light", "Graphite", "Noir", "Midnight", "Ocean", "Violet", "Amethyst", "Arctic",
    "Pearl", "Emerald", "Rose", "Frosted Blue", "FGO Glass", "Cyber Neon", "Aurora", "Sunset",
    "Mint Glass", "Crimson", "Royal Purple", "Deep Space", "Candy", "Ice Glass", "Ember", "Forest",
    "Coffee", "Sand", "Lemon", "Olive", "Flamingo", "Turquoise", "Terminal", "Lilac",
}
local REMOVED_THEME_FALLBACK = {
    Graphite = "Dark", Midnight = "Dark", Ocean = "Dark", Emerald = "Dark", ["FGO Glass"] = "Dark",
    Aurora = "Dark", ["Deep Space"] = "Dark", Ember = "Dark", Forest = "Dark", Coffee = "Dark",
    Olive = "Dark", Turquoise = "Dark", Terminal = "Dark",
    Arctic = "Light", ["Frosted Blue"] = "Light", ["Mint Glass"] = "Light",
    ["Ice Glass"] = "Light", Sand = "Light", Lemon = "Light",
    ["Deep Ocean"] = "Midnight Blue", ["Emerald Night"] = "Forest Moss",
    ["Arctic Sky"] = "Burgundy Cream", Solarized = "Graphite Amber",
    ["Matcha Cream"] = "Black Ice", ["Electric Lime"] = "Sakura Milk",
    ["Copper Patina"] = "Desert Sand", ["Marine Coral"] = "Lavender Paper",
    ["Slate Cyan"] = "Mint Porcelain", ["Cloud Blue"] = "Retro Terminal",
}


local TRANSPARENCY_SET = { None = true, Sidebar = true, Content = true, Both = true }

local Settings = {
    settingsVersion = SCRIPT_VERSION,
    themeIndex = 2,
    themeName = "Light",
    uiFontIndex = fontIndex(DEFAULT_FONT_NAME),
    uiFontSize = DEFAULT_FONT_SIZE,
    transparency = true,
    transparencyMode = "Both",
    customMaxPlayers = 6,
    infoSizeMode = "Medium",
    recentServerIds = {},
    statProfiles = {},
    firstJoin = nil,

    antiAfk = false,
    processGrid = false,
    collectDrops = false,
    completeTasks = false,
    constructBuilding = false,
    smartProcessing = true,

    spinReward = false,
    dailyReward = false,
    claimInbox = false,
    mergeEvent = false,
    handleObstacleCourse = false,
    obstacleDifficulty = "Hard",

    clearBubbles = false,
    autoTipJar = false,
    vendorActive = false,
    vendorAutoFree = false,
    vendorSelectedItem = nil,
    vendorSelectedItemKey = nil,
    vendorQuantities = {},
    walkSpeed = 50,
    mergeSpeed = 5,
    orderSpeed = 5,
    -- Highest-value orders that drive demand (1..4).
    orderFocus = 2,
    orderStrategy = "Balanced",
    buildPriority = "Balanced",
    uiSize = 10,
    energyTP = false,
    energyTPWaitBefore = 5,   -- secondes avant d'appuyer sur E
    energyTPWaitAfter = 5,    -- secondes apres E avant la position suivante
    energyTPInterval = 5,     -- minutes de pause entre deux cycles
    energyTPSelected = { 1, 2, 3, 4, 5, 6 }, -- positions choisies
}

local State = {
    running = true,
    theme = nil,
    uiFont = nil,
    uiFontStrong = nil,
    uiFontName = DEFAULT_FONT_NAME,
    uiFontSize = DEFAULT_FONT_SIZE,
    activePage = nil,
    sbCollapsed = false,
    sessionMerges = 0,
    lastCoins = nil,
    lastEnergy = nil,
    lastGems = nil,
    -- Paid taps require energy and suppress unchanged slot signatures.
    paidTapNoopGuard = nil,
    -- Capped, on-change grid diagnostics.
    energyGuardDiagLast = nil,
    energyGuardDiagCount = 0,
    orderFocusDiagLast = nil,
    orderFocusDiagCount = 0,
    -- Daily diagnostics deduplicate per channel and reset with the toggle.
    dailyDiagLastByKey = nil,
    dailyStateDiagCount = 0,
    -- Completed Daily UI scans publish into this cache.
    dailyGuiScanAt = nil,
    dailyGuiScanBusy = false,
    dailyGuiIdx = nil,
    dailyGuiEv = nil,
    vendorActive = false,
    vendorBuyCounts = {},
    vendorLocalConsumed = {},
    vendorLocalConsumedAt = {},
    vendorServerBought = {},
    -- Refresh merchant choices only when replicated state changes.
    vendorOfferSig = nil,
    pickupQueue = {},
    pickupQueued = {},
    pickupWorkerBusy = false,
    pickupWakePending = false,
    pickupWakeQueued = false,
    pickupSeedEpoch = 0,
    vendorOfferKeys = {},
    recentServers = {},
    openDropdown = nil,
    lastPickupTeleportAt = nil,   -- anti-overlap: grid cycles skip the teleport frame
    lastOrderRemoteBatch = 0,
    lastOrderDemandBuild = 0,
    cachedOrderDemand = nil,
    cachedOrderDemandFocus = nil,
    cachedOrderStrategy = nil,
    cachedSelectedOrders = nil,
    cachedOrderAll = nil,
    cachedOrderReservations = nil,
    selectedOrders = {},
    orderMemory = {},
    orderProducibleByIdentity = {},
    orderProductionCursor = 1,
    orderLastActionAt = {},
    resourceFamilyCache = {},
    gridBagPending = nil,
    gridBagFailedStates = {},
    gridBagFailedOrder = {},
    gridBagTurn = false,
    eventGridBusy = false,
    eventSchedulerGeneration = 0,
    sharedMergeTurn = "event",
    eventMergeYieldToMain = false,
    eventServerSignalSerial = 0,
    eventLastServerSignal = nil,
    gridRemoteWindowAt = 0,
    gridRemoteWindowCount = 0,
    lastAnyGridRemoteAt = 0,
    lastGridActionSig = {},
    spinBusy = false,
    spinConsumed = false,
    spinGeneration = 0,
    spinLastAvailability = nil,
    spinSawExplicitEmpty = false,
    spinSawUiResetBlock = false,
    spinPending = nil,
    spinSignalEpoch = 0,
    spinUiEvidenceEpoch = 0,
    -- Daily dispatches only proven slots and guards one in-flight confirmation.
    dailyBurstActive = false,
    dailyBurstToken = nil,
    dailyToggleGeneration = 0,
    dailyAvailabilityGeneration = 0,
    dailyHadClaimable = false,
    dailyPositiveIdentity = nil,
    dailyTriedSlots = {},
    dailyGuiUnavailableSlots = {},
    dailyGuiNegativeAt = nil,
    dailyCensusAt = 0,
    -- Tip Jar triggers once per full edge and re-arms below full.
    tipJarWasFull = false,
    tipJarFullSig = nil,
    tipJarFillDiagLast = nil,
    tipJarFillDiagCount = 0,
    tipJarFireDiagLast = nil,
    tipJarFireDiagCount = 0,
    staleActionGuard = nil,
    bubbleGuard = nil,
    orderServeCursor = 1,
    orderServeStage = 0,
    orderServeKey = nil,
    lastOrderRemoteSuccess = 0,
    lastOrderUiFallbackScan = 0,
    lastBubbleGridScan = 0,
    lastGridCycleDuration = 0,
    lastStatsUpdate = 0,
    lastRuntimeSave = tick(),
    runtimeDirty = false,
    runtimeCheckpoint = tick(),
    bootedAt = tick(),
    obbyBusy = false,
    obbyState = "idle",
    obbyResetObserved = false,
    obbyAvailabilityGeneration = 0,
    obbyLastAvailability = nil,
    obbyLastReadyCycle = nil,
    obbyAttemptedGeneration = nil,
    obbyPendingStart = nil,
    obbyLastStart = nil,
    obbyCooldown = nil,
    obbyReadyAt = nil,
    obbyRemaining = nil,
    obbyLastAttemptedReadyAt = nil,
    obbyWorldEpoch = 0,
    obbyWorldAddedEpoch = 0,
    obbyRunningSignalEpoch = 0,
    currentBuild = nil,
    buildUnknownDiagSeen = {},
    lastAfk = 0,
    afkConn = nil,
    afkToken = nil,
    afkDisabledConns = nil,
    connections = {},
    dragStop = nil,
    dragActive = false,
    backendReady = false,
    loopsStarted = false,
    closed = false,
}

-- Every scheduled callback belongs to this run, including delayed confirmations.
local nativeTask = task
local task = clone(nativeTask)
State.ownedTasks = {}
State.scheduleTask = function(kind, seconds, callback, ...)
    if State.closed then return nil end
    local args = table.pack(...)
    local thread
    thread = coroutine.create(function()
        local ok, err = xpcall(function()
            if type(callback) == "thread" then
                local resumed, result = coroutine.resume(callback, unpackArgs(args, 1, args.n))
                if not resumed then error(result, 0) end
            else
                callback(unpackArgs(args, 1, args.n))
            end
        end, debug.traceback)
        State.ownedTasks[thread] = nil
        if not ok then error(err, 0) end
    end)
    State.ownedTasks[thread] = kind
    if kind == "delay" then nativeTask.delay(seconds, thread)
    elseif kind == "defer" then nativeTask.defer(thread)
    else nativeTask.spawn(thread) end
    return thread
end
task.spawn = function(fn, ...) return State.scheduleTask("spawn", nil, fn, ...) end
task.defer = function(fn, ...) return State.scheduleTask("defer", nil, fn, ...) end
task.delay = function(seconds, fn, ...) return State.scheduleTask("delay", seconds, fn, ...) end
task.cancel = function(thread)
    if thread then State.ownedTasks[thread] = nil; nativeTask.cancel(thread) end
end
State.cancelTaskField = function(field)
    local thread = State[field]
    State[field] = nil
    if thread and thread ~= coroutine.running() then pcall(task.cancel, thread) end
end
State.cancelOwnedTasks = function()
    local current = coroutine.running()
    for thread in pairs(State.ownedTasks) do
        State.ownedTasks[thread] = nil
        if thread ~= current then pcall(nativeTask.cancel, thread) end
    end
end

local UI = {
    screen = nil,
    main = nil,
    clip = nil,
    sidebar = nil,
    content = nil,
    pages = {},
    tabs = {},
    themed = {},
    fonts = {},
    fontRegistry = setmetatable({}, { __mode = "k" }),
    stats = {},
    -- Shared design tokens for every UI builder.
    -- Radii: window 10, panels/cards 8, controls 6, small indicators 2-4.
    -- Stroke values are transparencies; thickness stays at or below one pixel.
    metrics = {
        outerRadius = 10,
        panelRadius = 8,
        controlRadius = 6,
        indicatorRadius = 2,
        outerStroke = 0.42,
        panelStroke = 0.58,
        rowStroke = 0.84,
        controlStroke = 0.86,
        -- Expanded dropdown list: one moderate hairline, same family as the
        -- other panels. Deliberately in the 0.45-0.65 band, never near-solid.
        menuStroke = 0.55,
        separatorStroke = 0.82,
        outerThickness = 1,
        panelThickness = 1,
        rowThickness = 0.75,
        controlThickness = 0.75,
        menuThickness = 0.8,
        rowHeight = 28,
        tabHeight = 26,
        iconSize = 14,
        pageGap = 5,
        sectionGap = 8,
        contentPadding = 10,
        hoverTime = 0.12,
    },
    -- Bounded data-only diagnostics buffer. No Home renderer is attached.
    logBuf = {},
    -- Async callbacks publish property goals as data; the single UI renderer
    -- applies them outside drag, then flushes the queued goals after release.
    pendingVisualProps = setmetatable({}, { __mode = "k" }),
    pendingVisualDirty = false,
    pendingCanvasSizes = setmetatable({}, { __mode = "k" }),
    pendingDropdownUpdates = setmetatable({}, { __mode = "k" }),
    pendingNotifications = {},
    pendingNotificationDismissals = setmetatable({}, { __mode = "k" }),
    themeDirty = false,
    fontDirty = false,
    viewportFitDirty = false,
    notifications = {},
    vendorDropdown = nil,
    vendorStatusDot = nil,
    infoOverlay = nil,
}

local Data = {
    LocalData = nil,
    Items = {},
    InventoryItems = {},
    CurrencyInfo = {},
    GridSize = 60,
    BuildConfig = nil,
    MerchantInfo = nil,
    EventMergeInfo = nil,
    ObbyInfo = nil,
    ReplicaSignal = nil,
    ReplicaID = nil,
    ReplicaIDs = {},
    ReplicaIDsSeenAt = {},
    Events = {},
}

local OBBY_DIFFICULTY_FALLBACK = { "Easy", "Medium", "Hard", "Evil" }

local function obbyDifficultyChoices()
    local choices, seen = {}, {}
    local function add(value)
        if type(value) ~= "string" or value == "" or seen[value] then return end
        seen[value] = true
        choices[#choices + 1] = value
    end

    local info = type(Data.ObbyInfo) == "table" and Data.ObbyInfo or nil
    local order = info and info.Order
    if type(order) == "table" then
        for _, difficulty in ipairs(order) do add(difficulty) end
    end

    if info and type(info.Difficulties) == "table" then
        for _, difficulty in ipairs(OBBY_DIFFICULTY_FALLBACK) do
            if info.Difficulties[difficulty] ~= nil then add(difficulty) end
        end
        local extra = {}
        for difficulty in pairs(info.Difficulties) do
            if type(difficulty) == "string" and not seen[difficulty] then
                extra[#extra + 1] = difficulty
            end
        end
        table.sort(extra)
        for _, difficulty in ipairs(extra) do add(difficulty) end
    end

    if #choices == 0 then
        for _, difficulty in ipairs(OBBY_DIFFICULTY_FALLBACK) do add(difficulty) end
    end
    return choices
end

local Limiter = { nextAt = {} }
local Daily = {}
local Stats = {}
local REMOTE_INTERVALS = {
    ["MergeGrid.Collect"] = 0.06,
    ["MergeGrid.Tap"] = 0.08,
    ["MergeGrid.TapAutoGen"] = 0.08,
    ["MergeGrid.Merge"] = 0.018,
    ["MergeGrid.InboxRetrieve"] = 0.25,
    ["MergeGrid.BreakBubble"] = 0.08,
    ["Orders.Serve"] = 0.08,
    ["Orders.Complete"] = 0.08,
    ["Order.Serve"] = 0.08,
    ["EventMergeGrid.Collect"] = 0.14,
    ["EventMergeGrid.Tap"] = 0.16,
    ["EventMergeGrid.TapAutoGen"] = 0.18,
    ["EventMergeGrid.Merge"] = 0.06,
    ["EventMergeGrid.InboxRetrieve"] = 0.12,
    ["EventMergeGrid.Dig"] = 0.30,
}

local LOOP = {
    grid = 0.45,
    bubbles = 1.40,
    pickup = 4.0, -- rare recovery watchdog; SpawnPickup/ChildAdded drive normal work
    build = 1.25,
    daily = 1.25, -- existing Daily cadence; Auto Spin no longer has a polling loop
    vendor = 3.5,
    walkSpeed = 2.0,
}

local function speedInterval(speed, slow, fast)
    speed = math.clamp(tonumber(speed) or 5, 1, 10)
    local alpha = (speed - 1) / 9
    return slow - ((slow - fast) * alpha)
end

State.sharedMergeInterval = function(speed)
    -- One user curve for both grids. Per-remote server limiters remain minimum
    -- safety floors; they do not create a second user-visible speed curve.
    -- v0.2: faster at every step (speed 10: 0.14 s -> 0.09 s per action).
    return speedInterval(speed, 0.55, 0.09)
end

State.effectiveEventInboxSpeed = function()
    return math.max(1, math.clamp(tonumber(Settings.mergeSpeed) or 5, 1, 10) - 2)
end

State.keySnapshot = function(tbl)
    local keys = {}
    for key in pairs(type(tbl) == "table" and tbl or {}) do
        keys[#keys + 1] = key
    end
    return keys
end

local Perf = {
    busyUntil = 0,
    lastHeavyWork = 0,
    lastMergeFrame = 0,
    lastOrdersFrame = 0,
}

-- Debug-only CPU samples exclude scheduler waits.
State.perfRecord = function(name, elapsed)
    if not Settings.perfDiag then return end
    local stats = State.perfStats
    if not stats then
        stats = {}
        State.perfStats = stats
    end
    local rec = stats[name]
    if not rec then
        rec = { calls = 0, total = 0, max = 0 }
        stats[name] = rec
    end
    elapsed = math.max(0, tonumber(elapsed) or 0)
    rec.calls = rec.calls + 1
    rec.total = rec.total + elapsed
    if elapsed > rec.max then rec.max = elapsed end
end

State.perfCall = function(name, fn, ...)
    local started = Settings.perfDiag and os.clock() or nil
    local thread, sample
    if started then
        thread = coroutine.running()
        State.perfActiveSamples = State.perfActiveSamples or {}
        sample = { excluded = 0, previous = State.perfActiveSamples[thread] }
        State.perfActiveSamples[thread] = sample
    end
    local result = table.pack(pcall(fn, ...))
    if started then
        State.perfActiveSamples[thread] = sample.previous
        if sample.previous then sample.previous.excluded = sample.previous.excluded + sample.excluded end
        State.perfRecord(name, os.clock() - started - sample.excluded)
    end
    if result[1] == false then
        State.perfErrorSeen = State.perfErrorSeen or {}
        local message = "[" .. tostring(name) .. "] " .. tostring(result[2])
        local now = os.clock()
        local last = State.perfErrorSeen[message] or 0
        if last == 0 or now - last >= 10 then
            State.perfErrorSeen[message] = now
            if UI and UI.log then UI.log(message, "Error", "ERROR") else warn(message) end
        end
    end
    return unpackArgs(result, 1, result.n)
end

State.perfYield = function(duration)
    if not Settings.perfDiag then return task.wait(duration) end
    local started, thread = os.clock(), coroutine.running()
    local result = table.pack(task.wait(duration))
    local sample = State.perfActiveSamples and State.perfActiveSamples[thread]
    if sample then sample.excluded = sample.excluded + (os.clock() - started) end
    return unpackArgs(result, 1, result.n)
end

State.perfScan = function(name, objects)
    if not Settings.perfDiag then return end
    local scans = State.perfScans
    if not scans then
        scans = {}
        State.perfScans = scans
    end
    local rec = scans[name]
    if not rec then
        rec = { scans = 0, objects = 0 }
        scans[name] = rec
    end
    rec.scans = rec.scans + 1
    rec.objects = rec.objects + math.max(0, tonumber(objects) or 0)
end

State.perfRemote = function(module)
    if not Settings.perfDiag then return end
    State.remoteCount = State.remoteCount or {}
    module = tostring(module or "unknown")
    State.remoteCount[module] = (State.remoteCount[module] or 0) + 1
end

local function markHeavyWork(duration)
    duration = tonumber(duration) or 0
    if duration > 0.10 then
        Perf.busyUntil = math.max(Perf.busyUntil, tick() + 0.12)
    elseif duration > 0.075 then
        Perf.busyUntil = math.max(Perf.busyUntil, tick() + 0.06)
    end
end

local function performanceBusy()
    return tick() < (Perf.busyUntil or 0)
end

local refreshVendorDropdown
local scheduleVendorDropdownRefresh
local vendorMerchantSignature
local setVendorAutoFreeStatus

function Stats.loadSettings()
    local loadedHasVersion = false
    local loadedThemeName, loadedThemeIndex
    local settingsMigrated = false
    local removedSettingKeys = {
        [table.concat({ "pickup", "Batch", "Size" })] = true,
        infoSizeScale = true,
        perfDiag = true,
        textWeight = true,
        buildPriority = true,
    }
    pcall(function()
        local fileName = nil
        if isfile and isfile(CONFIG_FILE) then
            fileName = CONFIG_FILE
        elseif isfile and isfile(LEGACY_CONFIG_FILE) then
            fileName = LEGACY_CONFIG_FILE
        end
        if fileName then
            local ok, decoded = pcall(Services.HttpService.JSONDecode, Services.HttpService, readfile(fileName))
            if ok and type(decoded) == "table" then
                loadedHasVersion = decoded.settingsVersion ~= nil
                loadedThemeName, loadedThemeIndex = decoded.themeName, decoded.themeIndex
                for k, v in pairs(decoded) do
                    if removedSettingKeys[k] then
                        settingsMigrated = true
                    else
                        Settings[k] = v
                    end
                end
            end
        end
    end)

    -- Reset visual defaults only for configs that predate settings versioning.
    -- A plain version bump must NOT wipe the user's saved theme/font/etc.
    if not loadedHasVersion then
        Settings.themeIndex = 2
        Settings.uiFontIndex = fontIndex(DEFAULT_FONT_NAME)
        Settings.uiFontSize = DEFAULT_FONT_SIZE
        Settings.transparencyMode = "Both"
        Settings.transparency = true
        Settings.walkSpeed = 50
        Settings.obstacleDifficulty = "Hard"
    end
    Settings.settingsVersion = SCRIPT_VERSION

    if not Settings.firstJoin then
        Settings.firstJoin = os.time()
    end
    Settings.uiFontIndex = tonumber(Settings.uiFontIndex) or fontIndex(DEFAULT_FONT_NAME)
    if Settings.uiFontIndex < 1 or Settings.uiFontIndex > #FONT_LIST then
        Settings.uiFontIndex = fontIndex(DEFAULT_FONT_NAME)
    end
    -- Migrate only the obsolete default; preserve explicit font choices.
    if not Settings.fontMigratedC21 then
        Settings.fontMigratedC21 = true
        if FONT_LIST[Settings.uiFontIndex] == "Cartoon" and tonumber(Settings.uiFontSize) == 10 then
            Settings.uiFontIndex = fontIndex(DEFAULT_FONT_NAME)
            Settings.uiFontSize = DEFAULT_FONT_SIZE
        end
    end
    Settings.uiFontSize = math.clamp(tonumber(Settings.uiFontSize) or DEFAULT_FONT_SIZE, 8, 18)
    -- Resolve legacy theme indexes, then map removed names by luminance.
    do
        local savedName = type(loadedThemeName) == "string" and loadedThemeName or nil
        local savedIndex = tonumber(loadedThemeIndex)
        if not savedName and savedIndex and savedIndex % 1 == 0 then
            savedName = LEGACY_THEME_NAMES[savedIndex]
        end
        local resolved = savedName and THEMES.indexOfName(savedName) or nil
        if not resolved then
            local fallback = savedName and REMOVED_THEME_FALLBACK[savedName] or nil
            resolved = THEMES.indexOfName(fallback or "Light") or 2
        end
        Settings.themeIndex = resolved
        Settings.themeName = THEMES[Settings.themeIndex].name
        settingsMigrated = settingsMigrated or (
            (loadedThemeName ~= nil or loadedThemeIndex ~= nil)
            and (loadedThemeName ~= Settings.themeName
                or tonumber(loadedThemeIndex) ~= Settings.themeIndex)
        )
    end
    if Settings.infoSizeMode == "Compact" then
        Settings.infoSizeMode = "Small"
    end
    if Settings.infoSizeMode == "Normal" or Settings.infoSizeMode == "Wide" then
        Settings.infoSizeMode = "Medium"
    end
    if Settings.infoSizeMode == "Full" then
        Settings.infoSizeMode = "Extra Large"
    end
    if not ({ Small = true, Medium = true, Large = true, ["Extra Large"] = true })[Settings.infoSizeMode] then
        Settings.infoSizeMode = "Medium"
    end
    Settings.playerFilter = nil
    Settings.customMaxPlayers = math.clamp(tonumber(Settings.customMaxPlayers) or 6, 1, 6)
    Settings.mergeSpeed = math.clamp(tonumber(Settings.mergeSpeed) or 5, 1, 10)
    Settings.orderSpeed = math.clamp(tonumber(Settings.orderSpeed) or 5, 1, 10)
    Settings.orderFocus = math.clamp(math.floor(tonumber(Settings.orderFocus) or 2), 1, 4)
    -- Only Normal/Smart remain. Old Reward saves migrate to Smart.
    if Settings.orderStrategy ~= "Balanced" then
        Settings.orderStrategy = "Balanced"
        settingsMigrated = true
    end
    -- Preserve the existing build backend in its verified natural ordering.
    Settings.buildPriority = "Balanced"
    Settings.uiSize = math.clamp(tonumber(Settings.uiSize) or 10, 1, 20)
    Settings.energyTP = Settings.energyTP == true
    Settings.energyTPWaitBefore = math.clamp(math.floor(tonumber(Settings.energyTPWaitBefore) or 5), 1, 600)
    Settings.energyTPWaitAfter = math.clamp(math.floor(tonumber(Settings.energyTPWaitAfter) or 5), 1, 600)
    Settings.energyTPInterval = math.clamp(math.floor(tonumber(Settings.energyTPInterval) or 5), 1, 120)
    do
        local picked, seenPos = {}, {}
        if type(Settings.energyTPSelected) == "table" then
            for _, value in ipairs(Settings.energyTPSelected) do
                local n = math.floor(tonumber(value) or 0)
                if n >= 1 and n <= 6 and not seenPos[n] then
                    seenPos[n] = true
                    picked[#picked + 1] = n
                end
            end
            table.sort(picked)
        else
            picked = { 1, 2, 3, 4, 5, 6 }
        end
        Settings.energyTPSelected = picked
    end
    if type(Settings.recentServerIds) ~= "table" then
        Settings.recentServerIds = {}
    end
    if type(Settings.statProfiles) ~= "table" then
        Settings.statProfiles = {}
    end
    if type(Settings.vendorQuantities) ~= "table" then
        Settings.vendorQuantities = {}
    end
    State.recentServers = Settings.recentServerIds
    if game.JobId and game.JobId ~= "" then
        State.recentServers[game.JobId] = os.time()
    end
    if not TRANSPARENCY_SET[Settings.transparencyMode] then
        -- Compatibility with configs that only stored the old boolean toggle.
        Settings.transparencyMode = Settings.transparency == false and "None" or "Both"
    end
    Settings.transparency = Settings.transparencyMode ~= "None"

    State.theme = clone(THEMES[Settings.themeIndex].colors)
    State.uiFontName = FONT_LIST[Settings.uiFontIndex]
    State.uiFont = resolveFont(State.uiFontName, false)
    State.uiFontStrong = resolveFont(State.uiFontName, true)
    State.uiFontSize = Settings.uiFontSize
    State.vendorActive = Settings.vendorActive and true or false
    if settingsMigrated and Stats.saveSettings then task.defer(Stats.saveSettings) end
end

function Stats.saveSettings(allowClosed)
    if not writefile then
        return
    end
    if State.closed and not allowClosed then
        return
    end

    local ok, encoded = pcall(function()
        return Services.HttpService:JSONEncode(Settings)
    end)

    if not ok then
        return
    end

    local scheduledRunId = RUN_ID
    task.spawn(function()
        if not allowClosed and (State.closed
            or (_G and _G.MergeShopRunId ~= scheduledRunId)) then return end
        if allowClosed and _G and _G.MergeShopRunId ~= nil
            and _G.MergeShopRunId ~= scheduledRunId then return end
        pcall(function()
            writefile(CONFIG_FILE, encoded)
        end)
    end)
end

function Stats.queueSave(delaySeconds)
    if State.settingsSaveQueued then
        return
    end
    State.settingsSaveQueued = true
    local scheduledRunId = RUN_ID
    task.delay(delaySeconds or 2.0, function()
        State.settingsSaveQueued = false
        if State.closed or (_G and _G.MergeShopRunId ~= scheduledRunId) then return end
        if not State.statsDirty then return end
        State.lastStatSave = tick()
        State.statsDirty = false
        Stats.saveSettings()
    end)
end

function Stats.markDirty()
    State.statsDirty = true
    local now = tick()
    if now - (State.lastStatSave or 0) >= 5.0 then
        State.lastStatSave = now
        State.statsDirty = false
        Stats.saveSettings()
    else
        Stats.queueSave(2.0)
    end
end

function Stats.userProfile()
    local key = player and tostring(player.UserId) or "local"
    Settings.statProfiles = type(Settings.statProfiles) == "table" and Settings.statProfiles or {}
    local profile = Settings.statProfiles[key]
    if type(profile) ~= "table" then
        profile = { runtimeSeconds = 0, coinsSpent = 0, energySpent = 0, gemsSpent = 0 }
        Settings.statProfiles[key] = profile
    end
    profile.runtimeSeconds = tonumber(profile.runtimeSeconds) or 0
    profile.coinsSpent = tonumber(profile.coinsSpent) or 0
    profile.energySpent = tonumber(profile.energySpent) or 0
    profile.gemsSpent = tonumber(profile.gemsSpent) or 0
    return profile
end

function Stats.commitPendingSpent(force)
    local profile = Stats.userProfile()
    local pending = State.pendingSpent
    if type(pending) ~= "table" then
        return false
    end

    local changed = false
    for key, item in pairs(pending) do
        if type(item) == "table" and item.spentKey and item.amount and (force or item.confirmed) then
            local amount = math.max(0, tonumber(item.amount) or 0)
            if amount > 0 then
                profile[item.spentKey] = (tonumber(profile[item.spentKey]) or 0) + amount
                changed = true
            end
            if item.lastKey then
                State[item.lastKey] = tonumber(item.to) or State[item.lastKey]
            end
            pending[key] = nil
        end
    end

    if changed then
        Stats.markDirty()
    end
    return changed
end

function Stats.schedulePendingSpentCommit(spentKey, item)
    task.delay(1.25, function()
        if State.closed then
            return
        end
        local pending = State.pendingSpent
        if type(pending) ~= "table" or pending[spentKey] ~= item then
            return
        end
        item.confirmed = true
        Stats.commitPendingSpent(false)
    end)
end

function Stats.saveRuntimeProgress(force)
    if force then
        Stats.commitPendingSpent(true)
    end
    local profile = Stats.userProfile()
    local now = tick()
    local elapsed = math.max(0, now - (State.runtimeCheckpoint or now))
    if elapsed > 0 then
        profile.runtimeSeconds = profile.runtimeSeconds + elapsed
        State.runtimeCheckpoint = now
        State.runtimeDirty = true
    end
    if force or (State.runtimeDirty and now - (State.lastRuntimeSave or now) >= 30)
        or (State.statsDirty and now - (State.lastStatSave or 0) >= 5) then
        State.lastRuntimeSave = now
        State.lastStatSave = now
        State.runtimeDirty = false
        State.statsDirty = false
        Stats.saveSettings(force and State.closed)
    end
end

function Stats.formatTimeSpan(seconds)
    local n = math.max(0, math.floor(tonumber(seconds) or 0))
    if n >= 86400 then
        local days = math.floor(n / 86400)
        local hours = math.floor((n % 86400) / 3600)
        return tostring(days) .. "d " .. tostring(hours) .. "h"
    elseif n >= 3600 then
        local hours = math.floor(n / 3600)
        local minutes = math.floor((n % 3600) / 60)
        return tostring(hours) .. "h " .. tostring(minutes) .. "m"
    end
    return tostring(math.floor(n / 60)) .. "m"
end

UI.allStrokes = {}
UI.activeTweensByObject = setmetatable({}, { __mode = "k" })
UI.activeTweenGoalsByObject = setmetatable({}, { __mode = "k" })

function UI.activeTweenSnapshot()
    local snapshot = {}
    for object, tweenObject in pairs(UI.activeTweensByObject or {}) do
        snapshot[#snapshot + 1] = {
            object = object,
            tween = tweenObject,
            goals = UI.activeTweenGoalsByObject[object],
        }
    end
    return snapshot
end

function UI.cancelActiveTweenSnapshot(queueGoals)
    local snapshot = UI.activeTweenSnapshot()
    for _, entry in ipairs(snapshot) do
        local object, tweenObject, goals = entry.object, entry.tween, entry.goals
        if tweenObject then pcall(function() tweenObject:Cancel() end) end
        if queueGoals and object and goals then
            for property, value in pairs(goals) do
                if object ~= UI.main or property ~= "Position" then
                    UI.setVisualProperty(object, property, value)
                end
            end
        end
        if UI.activeTweensByObject[object] == tweenObject then
            UI.activeTweensByObject[object] = nil
            UI.activeTweenGoalsByObject[object] = nil
        end
    end
    return snapshot
end

-- Async/stat producers publish property goals as data. The single RenderStepped
-- UI renderer applies them from its safe UI context; drag never freezes the queue.
function UI.setVisualProperty(inst, property, value)
    if not inst or property == nil then return end
    local props = UI.pendingVisualProps[inst]
    if not props then
        props = {}
        UI.pendingVisualProps[inst] = props
    end
    props[property] = value
    UI.pendingVisualDirty = true
end

function UI.tween(obj, time, props, style, dir)
    if not obj then
        return nil
    end
    if State.dragActive then
        for property, value in pairs(props or {}) do
            UI.setVisualProperty(obj, property, value)
        end
        return nil
    end
    local duration = tonumber(time)
    if duration ~= nil and duration <= 0 then
        local previous = UI.activeTweensByObject[obj]
        if previous then pcall(function() previous:Cancel() end) end
        UI.activeTweensByObject[obj] = nil
        UI.activeTweenGoalsByObject[obj] = nil
        for property, value in pairs(props or {}) do
            if obj[property] ~= value then obj[property] = value end
        end
        return nil
    end
    local prevTween = UI.activeTweensByObject[obj]
    if prevTween then
        pcall(function()
            prevTween:Cancel()
        end)
        UI.activeTweensByObject[obj] = nil
    end

    local tweenInfo = TweenInfo.new(
        duration or 0.15,
        style or Enum.EasingStyle.Quad,
        dir or Enum.EasingDirection.Out
    )

    local tweenObject = Services.TweenService:Create(obj, tweenInfo, props)

    local completedConnection
    completedConnection = tweenObject.Completed:Connect(function()
        if UI.activeTweensByObject[obj] == tweenObject then
            UI.activeTweensByObject[obj] = nil
            UI.activeTweenGoalsByObject[obj] = nil
        end
        if completedConnection then
            UI.removeTrackedConnection(completedConnection)
            pcall(function() completedConnection:Disconnect() end)
            completedConnection = nil
        end
    end)
    if not State.closed then UI.trackConnection(completedConnection) end

    UI.activeTweensByObject[obj] = tweenObject
    UI.activeTweenGoalsByObject[obj] = props
    tweenObject:Play()
    return tweenObject
end

function UI.logicalLength(pixels)
    return pixels / math.max(0.001, UI.windowScale and UI.windowScale.Scale or 1)
end

function UI.setCanvasSize(scroller, size)
    if not scroller or size == nil then return end
    if State.dragActive then
        UI.pendingCanvasSizes[scroller] = size
        return
    end
    if scroller.Parent and scroller.CanvasSize ~= size then scroller.CanvasSize = size end
end

function UI.addCorner(parent, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius or 8)
    c.Parent = parent
    return c
end

function UI.addPadding(parent, top, right, bottom, left)
    local p = Instance.new("UIPadding")
    p.PaddingTop = UDim.new(0, top or 0)
    p.PaddingRight = UDim.new(0, right or 0)
    p.PaddingBottom = UDim.new(0, bottom or 0)
    p.PaddingLeft = UDim.new(0, left or 0)
    p.Parent = parent
    return p
end

function UI.regTheme(inst, role, area, stateFn)
    UI.themed[#UI.themed + 1] = { inst = inst, role = role, area = area, stateFn = stateFn }
end

function UI.regFont(inst, sizeOverride, stronger)
    if inst and (inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox")) then
        local existing = UI.fontRegistry[inst]
        if existing then
            if sizeOverride ~= nil then existing.size = sizeOverride end
            if stronger ~= nil then existing.stronger = stronger == true end
            inst.Font = existing.stronger and (State.uiFontStrong or State.uiFont) or State.uiFont
            return existing
        end
        if stronger == nil then
            local fontName = inst.Font and inst.Font.Name or ""
            stronger = inst.Font ~= State.uiFont and (
                fontName:find("Bold", 1, true) ~= nil
                or fontName:find("Semibold", 1, true) ~= nil
                or fontName:find("Black", 1, true) ~= nil
            )
        end
        inst.Font = stronger and (State.uiFontStrong or State.uiFont) or State.uiFont
        local entry = {
            inst = inst,
            size = sizeOverride,
            stronger = stronger == true,
        }
        UI.fontRegistry[inst] = entry
        UI.fonts[#UI.fonts + 1] = entry
        return entry
    end
end

function UI.addStroke(parent, transparency, thickness)
    -- A stroke on the CanvasGroup itself is outside its composited content.
    -- Put the outline INSIDE the same group so opacity, scale and visibility
    -- follow the exact same frame as the panel, with no independent tween.
    if parent:IsA("CanvasGroup") then
        local inset = (thickness or UI.metrics.rowThickness) * 0.5
        local border = Instance.new("Frame")
        border.Name = "CompositedBorder"
        border.BackgroundTransparency = 1
        border.BorderSizePixel = 0
        border.Active = false
        border.Interactable = false
        border.Size = UDim2.new(1, -inset * 2, 1, -inset * 2)
        border.Position = UDim2.fromOffset(inset, inset)
        border.ZIndex = 0
        border.Parent = parent
        local corner = parent:FindFirstChildOfClass("UICorner")
        if corner then corner:Clone().Parent = border end
        parent = border
    end
    local s = Instance.new("UIStroke")
    s.Color = State.theme.border
    s.Thickness = thickness or UI.metrics.rowThickness
    s.Transparency = transparency or UI.metrics.rowStroke
    s.Parent = parent
    UI.regTheme(s, "border")
    UI.allStrokes[#UI.allStrokes + 1] = s
    return s
end

-- Dropdown-only chevron: two rotated bars in a centered 16x16 box. Rotating the
-- returned frame by 180 flips it; bars follow theme.textSub.
function UI.chevron(parent, zIndex)
    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(0, 16, 0, 16)
    holder.AnchorPoint = Vector2.new(0.5, 0.5)
    holder.BackgroundTransparency = 1
    if zIndex then holder.ZIndex = zIndex end
    holder.Parent = parent
    for _, spec in ipairs({ { -1.7, 45 }, { 1.7, -45 } }) do
        local bar = Instance.new("Frame")
        bar.Size = UDim2.new(0, 6, 0, 2)
        bar.AnchorPoint = Vector2.new(0.5, 0.5)
        bar.Position = UDim2.new(0.5, spec[1], 0.5, 0)
        bar.Rotation = spec[2]
        bar.BackgroundColor3 = State.theme.textSub
        bar.BorderSizePixel = 0
        if zIndex then bar.ZIndex = zIndex end
        bar.Parent = holder
        UI.addCorner(bar, 1)
        UI.regTheme(bar, "subLine")
    end
    return holder
end

function UI.pruneRegistries()
    local function compact(list, alive)
        local write = 1
        for read = 1, #list do
            local value = list[read]
            if alive(value) then
                if write ~= read then list[write] = value end
                write = write + 1
            end
        end
        for index = #list, write, -1 do list[index] = nil end
    end
    compact(UI.themed, function(item)
        return item and item.inst and item.inst.Parent
    end)
    compact(UI.fonts, function(item)
        return item and item.inst and item.inst.Parent
    end)
    compact(UI.allStrokes, function(stroke)
        return stroke and stroke.Parent
    end)
    for _, entry in ipairs(UI.activeTweenSnapshot()) do
        local object, tweenObject = entry.object, entry.tween
        if not (object and object.Parent) then
            if tweenObject then pcall(function() tweenObject:Cancel() end) end
            if UI.activeTweensByObject[object] == tweenObject then
                UI.activeTweensByObject[object] = nil
                UI.activeTweenGoalsByObject[object] = nil
            end
        end
    end
end

function UI.trackConnection(conn)
    if conn then
        if State.closed then
            pcall(function()
                if conn.Disconnect then conn:Disconnect() end
            end)
            return conn
        end
        State.connections[#State.connections + 1] = conn
    end
    return conn
end

function UI.removeTrackedConnection(conn)
    for index = #State.connections, 1, -1 do
        if State.connections[index] == conn then
            table.remove(State.connections, index)
            return
        end
    end
end

function UI.disconnectAll()
    for _, conn in ipairs(State.connections) do
        pcall(function()
            if conn and conn.Disconnect then
                conn:Disconnect()
            end
        end)
    end
    State.connections = {}
    if State.openDropdown and State.openDropdown.close then
        pcall(function()
            State.openDropdown.close()
        end)
        State.openDropdown = nil
    end
    if State.afkConn then
        pcall(function()
            State.afkConn:Disconnect()
        end)
        State.afkConn = nil
    end
    if State.afkPulseTask then
        pcall(task.cancel, State.afkPulseTask)
        State.afkPulseTask = nil
    end
    if State.spinClockTask then
        pcall(task.cancel, State.spinClockTask)
        State.spinClockTask = nil
    end
    State.obbyClockToken = (State.obbyClockToken or 0) + 1
    State.obbyClockDue = nil
    if State.obbyClockTask then
        pcall(task.cancel, State.obbyClockTask)
        State.obbyClockTask = nil
    end
    State.afkToken = nil
    -- Restore stock idle reporters on shutdown when supported.
    if State.afkDisabledConns then
        for _, conn in ipairs(State.afkDisabledConns) do
            pcall(function()
                conn:Enable()
            end)
        end
        State.afkDisabledConns = nil
    end
    if State.dragStop then
        pcall(State.dragStop)
    end
end

function UI.shutdown(reason, destroyUi)
    if State.closed then
        return
    end
    State.closed = true
    State.running = false
    State.eventSchedulerGeneration = (State.eventSchedulerGeneration or 0) + 1
    State.eventGridBusy = false
    State.eventGridBusyGeneration = nil
    State.eventWakePending = false
    State.eventWakeQueued = false
    State.eventQueuedRevisionDirty = false
    State.eventPendingRevisionDirty = false
    State.eventFrameStepQueued = false
    State.eventFrameStepAt = nil
    State.eventFrameStepReason = nil
    State.eventFrameStepSameRevision = nil
    State.eventPendingDeadlineExpired = nil
    State.eventSnapshotCache = nil
    State.eventActionState = nil

    -- FIX: reset player settings when UI closes
    if player and player.Character then
        local hum = player.Character:FindFirstChild("Humanoid")
        if hum and Settings.walkSpeed ~= 16 then
            pcall(function()
                hum.WalkSpeed = 16
            end)
        end
    end

    -- FIX: stop all active vendor processes
    State.vendorActive = false
    Settings.vendorActive = false

    pcall(function()
        Stats.saveRuntimeProgress(true)
    end)
    if State.releaseBuildHold then
        pcall(State.releaseBuildHold)
    end
    if State.cancelObbyClockWake then
        pcall(State.cancelObbyClockWake)
    end
    if State.cancelSpinClockWake then
        pcall(State.cancelSpinClockWake)
    end
    if State.cancelObbyCompletion then
        pcall(State.cancelObbyCompletion, "shutdown")
    end
    Daily.cancelWake()
    State.cancelOwnedTasks()
    State.spinPending, State.obbyPendingStart, State.obbyCompletion = nil, nil, nil
    State.spinPendingTask, State.obbyPendingTask, State.obbyFinishTask = nil, nil, nil
    if UI.stopObbyOrbit then UI.stopObbyOrbit() end
    if UI.releasePreviewScroll then UI.releasePreviewScroll() end
    if UI.setPageScrollLock then
        UI.setPageScrollLock("obby", false)
        UI.setPageScrollLock("info", false)
    end
    UI.disconnectAll()
    UI.cancelActiveTweenSnapshot(false)
    State.pickupQueue, State.pickupQueued = {}, {}
    State.pickupDeferredQueue, State.pickupDeferredKeys = {}, {}
    State.pickupWorkerBusy = false
    State.pickupWakePending = false
    State.pickupWakeQueued = false
    if State.characterCFrameOwner == "pickup" then State.characterCFrameOwner = nil end
    if UI.obbyPreviewModel then
        pcall(function() UI.obbyPreviewModel:Destroy() end)
        UI.obbyPreviewModel = nil
    end
    if UI.screen and UI.screen.Parent and destroyUi ~= false then
        pcall(function()
            UI.screen:Destroy()
        end)
    end
    pcall(function()
        if _G and _G.MergeShopRunId == RUN_ID then
            _G.MergeShopShutdown = nil
            _G.MergeShopRunId = nil
            _G.DevToolsPanelShutdown = nil
            _G.DevToolsPanelRunId = nil
        end
    end)
end

pcall(function()
    if _G then
        _G.MergeShopRunId = RUN_ID
        _G.MergeShopShutdown = function(reason)
            UI.shutdown(reason, true)
        end
        _G.DevToolsPanelRunId = RUN_ID
        _G.DevToolsPanelShutdown = _G.MergeShopShutdown
    end
end)

function UI.areaTransparent(area)
    local mode = Settings.transparencyMode or (Settings.transparency == false and "None" or "Both")
    return mode == "Both" or mode == area
end

function UI.transparencyFor(role, area)
    if role == "main" then
        -- A translucent base closes gaps between adjacent panels.
        return (Settings.transparencyMode or "Both") == "None" and 0 or 0.26
    end
    if role == "panel" then
        return UI.areaTransparent(area) and 0.38 or 0
    end
    if role == "row" then
        return UI.areaTransparent(area) and 0.22 or 0
    end
    if role == "tabActive" then
        return UI.areaTransparent("Sidebar") and 0.30 or 0
    end
    if role == "tab" then
        return 1
    end
    if role == "button" then
        return UI.areaTransparent(area) and 0.16 or 0
    end
    return nil
end

function UI.paintTabs()
    local c = State.theme
    for name, tab in pairs(UI.tabs) do
        local active = name == State.activePage
        if tab.button then
            local hoverTween = UI.activeTweensByObject[tab.button]
            if hoverTween then
                pcall(function() hoverTween:Cancel() end)
                UI.activeTweensByObject[tab.button] = nil
                UI.activeTweenGoalsByObject[tab.button] = nil
            end
            tab.button.BackgroundTransparency = 1
            tab.button.BackgroundColor3 = c.panelHover
        end
        if tab.activeHighlight then
            tab.activeHighlight.BackgroundColor3 = c.panelHover
            tab.activeHighlight.BackgroundTransparency = active
                and UI.transparencyFor("tabActive", "Sidebar") or 1
        end
        if tab.indicator then
            tab.indicator.BackgroundTransparency = active and 0 or 1
        end
        if tab.label then tab.label.TextColor3 = active and c.text or c.textSub end
        if tab.icon and tab.icon.Parent then
            tab.icon.ImageColor3 = active and c.accent or c.textSub
        end
    end
end

function UI.applyTheme()
    if State.dragActive then
        UI.themeDirty = true
        return
    end
    UI.themeDirty = false
    local perfStarted = Settings.perfDiag and os.clock() or nil
    local c = State.theme
    for _, item in ipairs(UI.themed) do
        local inst, role, area, stateFn = item.inst, item.role, item.area, item.stateFn
        if inst and inst.Parent then
            if role == "main" then
                inst.BackgroundColor3 = c.bg
            elseif role == "panel" then
                inst.BackgroundColor3 = c.panel
            elseif role == "row" then
                inst.BackgroundColor3 = c.panelInner
            elseif role == "button" then
                inst.BackgroundColor3 = c.panelInner
            elseif role == "hover" then
                inst.BackgroundColor3 = c.panelHover
            elseif role == "solidPanel" then
                -- Panel color without the area transparency: focused surfaces
                -- (zoom modal) keep their own near-solid plate.
                inst.BackgroundColor3 = c.panel
            elseif role == "solidRow" then
                inst.BackgroundColor3 = c.panelInner
            elseif role == "solidHover" then
                inst.BackgroundColor3 = c.panelHover
            elseif role == "border" then
                inst.Color = c.border
            elseif role == "line" then
                inst.BackgroundColor3 = c.border
            elseif role == "subLine" then
                inst.BackgroundColor3 = c.textSub
            elseif role == "accent" then
                inst.BackgroundColor3 = c.accent
            elseif role == "text" and inst:IsA("GuiObject") then
                inst.TextColor3 = c.text
            elseif role == "sub" and inst:IsA("GuiObject") then
                inst.TextColor3 = c.textSub
            elseif role == "statLabel" and inst:IsA("GuiObject") then
                inst.TextColor3 = c.statLabel
                inst.TextTransparency = 0
            elseif role == "statValue" and inst:IsA("GuiObject") then
                inst.TextColor3 = c.statValue
                inst.TextTransparency = 0
            elseif role == "statSection" and inst:IsA("GuiObject") then
                inst.TextColor3 = c.statSection
                inst.TextTransparency = 0
            elseif role == "tlRed" then
                inst.BackgroundColor3 = c.tlRed
            elseif role == "tlYellow" then
                inst.BackgroundColor3 = c.tlYellow
            elseif role == "tlGreen" then
                inst.BackgroundColor3 = c.tlGreen
            elseif role == "togglePill" then
                inst.BackgroundColor3 = stateFn() and c.accent or c.panelHover
            elseif role == "toggleKnob" then
                inst.BackgroundColor3 = stateFn() and c.accentText or c.knob
            end

            local t = UI.transparencyFor(role, area)
            if t and inst:IsA("GuiObject") then
                inst.BackgroundTransparency = t
            end
        end
    end

    UI.paintTabs()

    local openDropdown = State.openDropdown
    if openDropdown and openDropdown.applyOpenVisual then
        openDropdown.applyOpenVisual(false)
    end
    if perfStarted then State.perfRecord("applyTheme", os.clock() - perfStarted) end
end

function UI.setSidebarCollapsed(value, animate)
    if not UI.sidebar or not UI.content then
        return
    end

    State.sbCollapsed = value and true or false
    local sidebarWidth = State.sbCollapsed and ICON_RAIL_WIDTH or SIDE_EXP
    local time = animate and 0.22 or 0

    UI.tween(UI.sidebar, time, {
        Size = UDim2.new(0, sidebarWidth, 1, -(TITLEBAR_H + TOP_MARGIN + MARGIN)),
    })

    UI.tween(UI.content, time, {
        Size = UDim2.new(1, -(sidebarWidth + MARGIN + GAP + MARGIN), 1, -(TITLEBAR_H + TOP_MARGIN + MARGIN)),
        Position = UDim2.new(0, MARGIN + sidebarWidth + GAP, 0, TITLEBAR_H + TOP_MARGIN),
    })


    for _, tab in pairs(UI.tabs) do
        if tab.label then
            UI.tween(tab.label, time, {
                TextTransparency = State.sbCollapsed and 1 or 0,
            })
        end
    end
end

function UI.applyFont()
    if State.dragActive then
        UI.fontDirty = true
        return
    end
    UI.fontDirty = false
    -- Font changes are rare. A single bounded discovery pass guarantees legacy
    -- and dynamic labels join the same registry without per-frame scans.
    if UI.screen and UI.screen.Parent then
        for _, inst in ipairs(UI.screen:GetDescendants()) do
            if inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox") then
                UI.regFont(inst)
            end
        end
    end
    for _, item in ipairs(UI.fonts) do
        if item.inst and item.inst.Parent then
            pcall(function()
                item.inst.Font = item.stronger and (State.uiFontStrong or State.uiFont)
                    or State.uiFont
                if not item.size then
                    item.inst.TextSize = State.uiFontSize
                end
            end)
        end
    end
end

function UI.flushPendingVisuals()
    if State.closed or State.dragActive or not UI.pendingVisualDirty then return end
    UI.pendingVisualDirty = false
    local pendingProps = UI.pendingVisualProps
    UI.pendingVisualProps = setmetatable({}, { __mode = "k" })
    if next(pendingProps) ~= nil then
        for inst, props in pairs(pendingProps) do
            if inst and inst.Parent then
                for property, value in pairs(props) do
                    if inst[property] ~= value then inst[property] = value end
                end
            end
        end
    end
end

function UI.flushDeferredAfterDrag()
    if State.closed or State.dragActive then return end
    UI.dragFlushStage = 1
end

-- One bounded phase per RenderStepped prevents the release frame from applying
-- theme, fonts, CanvasSize, dropdowns and notifications in one monolithic burst.
function UI.stepDeferredAfterDrag()
    if State.closed or State.dragActive or not UI.dragFlushStage then return end
    local stage = UI.dragFlushStage
    if stage == 1 then
        UI.flushPendingVisuals()
        UI.dragFlushStage = 2
    elseif stage == 2 then
        local pendingCanvas = UI.pendingCanvasSizes
        UI.pendingCanvasSizes = setmetatable({}, { __mode = "k" })
        for scroller, size in pairs(pendingCanvas) do
            if scroller and scroller.Parent and scroller.CanvasSize ~= size then
                scroller.CanvasSize = size
            end
        end
        local pageName = UI.pendingPageSwitch
        UI.pendingPageSwitch = nil
        if pageName then UI.switchPage(pageName) end
        UI.dragFlushStage = 3
    elseif stage == 3 then
        if UI.fontDirty then UI.applyFont() end
        UI.dragFlushStage = 4
    elseif stage == 4 then
        if UI.themeDirty then UI.applyTheme() end
        UI.dragFlushStage = 5
    elseif stage == 5 then
        if UI.infoOpenPending then
            UI.infoOpenPending = nil
            UI.openInfoWindow()
        elseif UI.infoSizeDirty then
            UI.infoSizeDirty = nil
            UI.applyInfoSize(false)
        end
        if State.infoPlayersDirty and UI.refreshInfoPlayers then UI.refreshInfoPlayers() end
        if UI.obbyPreviewPending and UI.updateObbyPreview then
            local difficulty = UI.obbyPreviewPending
            UI.obbyPreviewPending = nil
            UI.updateObbyPreview(difficulty)
        end
        UI.dragFlushStage = 6
    elseif stage == 6 then
        local pendingDropdowns = UI.pendingDropdownUpdates
        UI.pendingDropdownUpdates = setmetatable({}, { __mode = "k" })
        for dropdown in pairs(pendingDropdowns) do
            if dropdown and dropdown.flushDeferredUpdate then dropdown.flushDeferredUpdate() end
        end
        if UI.vendorDropdownDirty and refreshVendorDropdown then
            UI.vendorDropdownDirty = false
            pcall(refreshVendorDropdown)
        end
        if UI.viewportFitDirty and UI.applyViewportFit then
            UI.viewportFitDirty = false
            UI.applyViewportFit(false)
        end
        UI.dragFlushStage = 7
    else
        local note, dismiss = next(UI.pendingNotificationDismissals)
        if note then
            UI.pendingNotificationDismissals[note] = nil
            pcall(dismiss)
            return
        end
        local pending = UI.pendingNotifications
        if #pending > 0 then
            local item = table.remove(pending, 1)
            UI.showNotification(item.title, item.sub, item.dur)
            return
        end
        UI.dragFlushStage = nil
    end
end

function UI.parentScreen(screen)
    local ok = false
    if gethui then
        ok = pcall(function()
            screen.Parent = gethui()
        end)
    end
    if not ok and PlayerGui then
        ok = pcall(function()
            screen.Parent = PlayerGui
        end)
    end
    if not ok then
        pcall(function()
            screen.Parent = Services.CoreGui
        end)
    end
    if not screen.Parent and player then
        local scheduledRunId = RUN_ID
        task.spawn(function()
            local pg = player:WaitForChild("PlayerGui", 3)
            if State.closed or (_G and _G.MergeShopRunId ~= scheduledRunId) then return end
            if pg and not screen.Parent then
                PlayerGui = pg
                pcall(function()
                    screen.Parent = pg
                end)
            end
        end)
    end
end

-- Single source of truth for notification geometry. Everything is derived from
-- the real window size (which already follows Settings.uiSize) and clamped, so
-- a small UI gets a compact toast, a large UI a slightly larger one, and no
-- toast is ever wider than the window or too small to read.
function UI.getNotificationMetrics()
    local viewport = UI.getViewportSize()
    local mainSize = UI.main and UI.main.Parent and UI.main.AbsoluteSize or nil
    local shellW = mainSize and mainSize.X > 0 and mainSize.X or WIN_W
    local shellH = mainSize and mainSize.Y > 0 and mainSize.Y or WIN_H
    local scale = math.clamp(shellW / WIN_W, 0.72, 1.55)

    local minWidth = 180
    local maxWidth = math.floor(math.min(shellW - 16, viewport.X - 24, 420))
    if maxWidth < minWidth then maxWidth = math.max(120, maxWidth) end
    local width = math.clamp(math.floor(248 * scale), minWidth, math.max(minWidth, maxWidth))

    local fontSize = math.clamp(math.floor(11 * scale + 0.5), 9, 15)
    local subFontSize = math.clamp(fontSize - 2, 8, 13)
    local padding = math.clamp(math.floor(8 * scale + 0.5), 5, 12)
    local iconSize = math.clamp(math.floor(3 * scale + 0.5), 2, 5)
    local titleH = fontSize + 6
    local subH = subFontSize + 5
    local height = math.clamp(titleH + subH + (padding * 2), 38, math.floor(shellH * 0.34))

    return {
        width = width,
        minWidth = minWidth,
        maxWidth = maxWidth,
        height = height,
        padding = padding,
        iconSize = iconSize,
        fontSize = fontSize,
        subFontSize = subFontSize,
        titleHeight = titleH,
        subHeight = subH,
        gap = math.clamp(math.floor(6 * scale + 0.5), 4, 10),
        cornerRadius = UI.metrics.panelRadius,
        stackOffset = math.clamp(math.floor(8 * scale + 0.5), 5, 12),
        margin = math.clamp(math.floor(12 * scale + 0.5), 8, 18),
    }
end

-- Re-stack every live toast against the current metrics. Called on resize and
-- whenever UI Size changes, so open notifications follow the window.
function UI.restackNotifications(animated)
    if State.dragActive then
        UI.notificationStackDirty = true
        return
    end
    UI.notificationStackDirty = false
    local m = UI.getNotificationMetrics()
    for i, n in ipairs(UI.notifications) do
        if n and n.Parent then
            local goalSize = UDim2.fromOffset(m.width, m.height)
            local goalPosition = UDim2.new(1, -(m.width + m.margin), 1,
                -((m.height + m.stackOffset) * i))
            if animated then
                UI.tween(n, 0.18, { Size = goalSize, Position = goalPosition })
            else
                n.Size = goalSize
                n.Position = goalPosition
            end
            local layout = n:FindFirstChild("NoteLayout")
            if layout then layout:Fire(m) end
        end
    end
end

function UI.showNotification(title, sub, dur)
    if State.dragActive then
        local pending = UI.pendingNotifications
        if #pending < 8 then
            pending[#pending + 1] = { title = title, sub = sub, dur = dur }
        end
        return
    end
    if not UI.screen or not UI.screen.Parent then
        return
    end
    local m = UI.getNotificationMetrics()
    local w, h = m.width, m.height
    local note = Instance.new("Frame")
    note.Size = UDim2.new(0, w, 0, h)
    note.Position = UDim2.new(1, 20, 1, -h - m.margin)
    note.BackgroundColor3 = State.theme.panel
    note.BackgroundTransparency = UI.transparencyFor("panel", "Content")
    note.BorderSizePixel = 0
    note.ZIndex = 500
    note.Parent = UI.screen
    UI.addCorner(note, UI.metrics.panelRadius)
    UI.addStroke(note, UI.metrics.outerStroke, UI.metrics.outerThickness)
    UI.regTheme(note, "panel", "Content")

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(0, m.iconSize, 1, -(m.padding * 2))
    bar.Position = UDim2.new(0, m.padding - 2, 0, m.padding)
    bar.BackgroundColor3 = State.theme.accent
    bar.BorderSizePixel = 0
    bar.ZIndex = 501
    bar.Parent = note
    UI.addCorner(bar, 2)
    UI.regTheme(bar, "accent")

    local textLeft = m.padding + m.iconSize + m.gap
    local tl = Instance.new("TextLabel")
    tl.Size = UDim2.new(1, -(textLeft + m.padding), 0, m.titleHeight)
    tl.Position = UDim2.new(0, textLeft, 0, m.padding)
    tl.BackgroundTransparency = 1
    tl.Text = title
    tl.Font = Enum.Font.GothamBold
    tl.TextSize = m.fontSize
    tl.TextColor3 = State.theme.text
    tl.TextXAlignment = Enum.TextXAlignment.Left
    tl.TextTruncate = Enum.TextTruncate.AtEnd
    tl.ZIndex = 501
    tl.Parent = note
    UI.regTheme(tl, "text")
    UI.regFont(tl, m.fontSize, true)

    local sl = Instance.new("TextLabel")
    sl.Size = UDim2.new(1, -(textLeft + m.padding), 0, m.subHeight)
    sl.Position = UDim2.new(0, textLeft, 0, m.padding + m.titleHeight)
    sl.BackgroundTransparency = 1
    sl.Text = sub or ""
    sl.Font = Enum.Font.GothamMedium
    sl.TextSize = m.subFontSize
    sl.TextColor3 = State.theme.textSub
    sl.TextXAlignment = Enum.TextXAlignment.Left
    -- Long messages wrap instead of being clipped to one truncated line.
    sl.TextWrapped = true
    sl.ZIndex = 501
    sl.Parent = note
    UI.regTheme(sl, "sub")
    UI.regFont(sl, m.subFontSize)

    -- Re-layout hook used by restackNotifications when the window changes size.
    local layout = Instance.new("BindableEvent")
    layout.Name = "NoteLayout"
    layout.Parent = note
    layout.Event:Connect(function(metrics)
        if not (note and note.Parent) then return end
        local left = metrics.padding + metrics.iconSize + metrics.gap
        bar.Size = UDim2.new(0, metrics.iconSize, 1, -(metrics.padding * 2))
        bar.Position = UDim2.new(0, metrics.padding - 2, 0, metrics.padding)
        tl.Size = UDim2.new(1, -(left + metrics.padding), 0, metrics.titleHeight)
        tl.Position = UDim2.new(0, left, 0, metrics.padding)
        tl.TextSize = metrics.fontSize
        sl.Size = UDim2.new(1, -(left + metrics.padding), 0, metrics.subHeight)
        sl.Position = UDim2.new(0, left, 0, metrics.padding + metrics.titleHeight)
        sl.TextSize = metrics.subFontSize
    end)

    table.insert(UI.notifications, 1, note)
    UI.restackNotifications(true)

    local function dismiss()
        for i, n in ipairs(UI.notifications) do
            if n == note then
                table.remove(UI.notifications, i)
                break
            end
        end
        if note and note.Parent then
            UI.tween(note, 0.22, { Position = UDim2.new(1, 24, 1, note.Position.Y.Offset) })
        end
        local function destroyNote()
            if State.dragActive then
                UI.pendingNotificationDismissals[note] = destroyNote
                return
            end
            if note and note.Parent then
                note:Destroy()
            end
        end
        task.delay(0.25, destroyNote)
        UI.restackNotifications(true)
    end
    task.delay(dur or 3, function()
        if State.closed then return end
        if State.dragActive then
            UI.pendingNotificationDismissals[note] = dismiss
            return
        end
        dismiss()
    end)
end

function UI.sectionTitle(parent, text, role, textSize)
    role = role or "sub"
    textSize = tonumber(textSize) or 10
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 0, 18)
    label.BackgroundTransparency = 1
    label.Text = text
    label.Font = Enum.Font.GothamBold
    label.TextSize = textSize
    label.TextColor3 = State.theme[role] or State.theme.textSub
    label.TextTransparency = 0
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = parent
    UI.regTheme(label, role)
    UI.regFont(label, textSize, true)
    return label
end

function UI.separator(parent)
    -- 1 px hairline centered in a transparent spacer: keeps breathing room above
    -- and below, never touches the panel sides, never reads as a heavy black bar.
    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, UI.metrics.sectionGap)
    holder.BackgroundTransparency = 1
    holder.Parent = parent
    local line = Instance.new("Frame")
    line.Size = UDim2.new(1, -24, 0, 1)
    line.Position = UDim2.new(0, 12, 0.5, 0)
    line.BackgroundColor3 = State.theme.border
    line.BackgroundTransparency = UI.metrics.separatorStroke
    line.BorderSizePixel = 0
    line.Parent = holder
    UI.regTheme(line, "line")
end

function UI.rowBase(parent, area, height)
    if Services.UserInputService.TouchEnabled then height = math.max(height or ITEM_H, 40) end
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, height or 36)
    row.BackgroundColor3 = State.theme.panelInner
    row.BorderSizePixel = 0
    row.Parent = parent
    UI.addCorner(row, UI.metrics.panelRadius)
    UI.regTheme(row, "row", area)
    return row
end

function UI.createButton(parent, text, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, Services.UserInputService.TouchEnabled and math.max(40, UI.metrics.rowHeight) or UI.metrics.rowHeight)
    btn.BackgroundColor3 = State.theme.panelInner
    btn.BorderSizePixel = 0
    btn.Text = text
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 11
    btn.TextColor3 = State.theme.text
    btn.AutoButtonColor = false
    btn.Parent = parent
    UI.addCorner(btn, UI.metrics.controlRadius)
    UI.addStroke(btn, UI.metrics.controlStroke, UI.metrics.controlThickness)
    UI.regTheme(btn, "button", "Content")
    UI.regTheme(btn, "text")
    UI.regFont(btn, 11, true)
    btn.MouseEnter:Connect(function()
        if State.dragActive then return end
        UI.tween(btn, UI.metrics.hoverTime, { BackgroundColor3 = State.theme.panelHover })
    end)
    btn.MouseLeave:Connect(function()
        if State.dragActive then return end
        UI.tween(btn, UI.metrics.hoverTime, { BackgroundColor3 = State.theme.panelInner })
    end)
    btn.Activated:Connect(function()
        if callback then
            callback()
        end
    end)
    return btn
end

function UI.createToggle(parent, text, default, callback)
    local state = default and true or false
    local row = UI.rowBase(parent, "Content", 28)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -46, 1, 0)
    label.Position = UDim2.new(0, 8, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.Font = State.uiFont
    label.TextSize = State.uiFontSize
    label.TextColor3 = State.theme.text
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextTruncate = Enum.TextTruncate.AtEnd
    label.Parent = row
    UI.regTheme(label, "text")
    UI.regFont(label)

    local pill = Instance.new("Frame")
    pill.Size = UDim2.new(0, 28, 0, 15)
    pill.Position = UDim2.new(1, -36, 0.5, -7.5)
    pill.BorderSizePixel = 0
    pill.Parent = row
    UI.addCorner(pill, 8)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 11, 0, 11)
    knob.BorderSizePixel = 0
    knob.Parent = pill
    UI.addCorner(knob, 6)

    local hit = Instance.new("TextButton")
    hit.Size = UDim2.new(1, 0, 1, 0)
    hit.BackgroundTransparency = 1
    hit.Text = ""
    hit.Parent = pill
    if Services.UserInputService.TouchEnabled then
        hit.Parent = row
        hit.ZIndex = 5
    end

    local function draw(animated)
        local pos = state and UDim2.new(1, -13, 0.5, -5.5) or UDim2.new(0, 2, 0.5, -5.5)
        local pc = state and State.theme.accent or State.theme.panelHover
        local kc = state and State.theme.accentText or State.theme.knob
        if animated then
            UI.tween(pill, 0.16, { BackgroundColor3 = pc })
            UI.tween(knob, 0.16, { Position = pos, BackgroundColor3 = kc })
        else
            pill.BackgroundColor3 = pc
            knob.BackgroundColor3 = kc
            knob.Position = pos
        end
    end

    local function set(v, quiet)
        state = v and true or false
        draw(true)
        if callback and not quiet then
            callback(state)
        end
    end

    hit.MouseButton1Click:Connect(function()
        set(not state)
    end)
    UI.regTheme(pill, "togglePill", nil, function()
        return state
    end)
    UI.regTheme(knob, "toggleKnob", nil, function()
        return state
    end)
    draw(false)
    return row, function()
        return state
    end, set
end

function UI.gestureIsTap(startPoint, point, startedAt, now, moved)
    return not moved and (point - startPoint).Magnitude <= 10 and now - startedAt <= 0.5
end

function UI.createDropdown(parent, title, options, defaultIndex, callback)
    local current = math.clamp(defaultIndex or 1, 1, math.max(#options, 1))
    local open = false
    local touchLayout = Services.UserInputService.TouchEnabled
    local headerHeight = touchLayout and 40 or 28
    local optionHeight = touchLayout and 36 or 22
    local pointerHover = Services.UserInputService.MouseEnabled
    local row = UI.rowBase(parent, "Content", 28)
    local rowStroke = row:FindFirstChildOfClass("UIStroke")
    row.ClipsDescendants = true
    row.ZIndex = 40
    if rowStroke then rowStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border end

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.48, -8, 0, headerHeight)
    label.Position = UDim2.new(0, 8, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = title
    label.Font = State.uiFont
    label.TextSize = State.uiFontSize
    label.TextColor3 = State.theme.text
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextTruncate = Enum.TextTruncate.AtEnd
    label.ZIndex = 61
    label.Parent = row
    UI.regTheme(label, "text")
    UI.regFont(label)

    local trigger = Instance.new("TextButton")
    trigger.Size = UDim2.new(0, 125, 0, headerHeight - 8)
    trigger.Position = UDim2.new(1, -133, 0, 4)
    trigger.BackgroundColor3 = State.theme.panelHover
    trigger.BorderSizePixel = 0
    trigger.Text = ""
    trigger.AutoButtonColor = false
    trigger.ZIndex = 62
    trigger.Parent = row
    UI.addCorner(trigger, UI.metrics.controlRadius)
    local triggerStroke = UI.addStroke(trigger, UI.metrics.controlStroke, 1)
    triggerStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.regTheme(triggerStroke, "border")
    UI.regTheme(trigger, "hover", "Content")

    local value = Instance.new("TextLabel")
    value.Size = UDim2.new(1, -24, 1, 0)
    value.Position = UDim2.new(0, 6, 0, 0)
    value.BackgroundTransparency = 1
    value.Text = options[current] or ""
    value.Font = State.uiFont
    value.TextSize = State.uiFontSize
    value.TextColor3 = State.theme.text
    value.TextXAlignment = Enum.TextXAlignment.Left
    value.TextTruncate = Enum.TextTruncate.AtEnd
    value.ZIndex = 63
    value.Parent = trigger
    UI.regTheme(value, "text")
    UI.regFont(value)

    local arrow = UI.chevron(trigger, 63)
    arrow.Position = UDim2.new(1, -9, 0.5, 0)

    local menuScroll = Instance.new("ScrollingFrame")
    menuScroll.Size = UDim2.new(1, -12, 0, 0)
    menuScroll.Position = UDim2.new(0, 6, 0, headerHeight + 2)
    menuScroll.BackgroundColor3 = State.theme.panelInner
    -- The expanded list keeps a near-solid plate so options never blend with
    -- the rows underneath, even when the Content area is translucent.
    menuScroll.BackgroundTransparency = UI.areaTransparent("Content") and 0.06 or 0
    menuScroll.BorderSizePixel = 0
    menuScroll.ScrollBarThickness = 3
    menuScroll.ScrollBarImageTransparency = 0.35
    menuScroll.ScrollBarImageColor3 = State.theme.textSub
    menuScroll.VerticalScrollBarInset = Enum.ScrollBarInset.Always
    menuScroll.Active = true
    menuScroll.ScrollingDirection = Enum.ScrollingDirection.Y
    menuScroll.ClipsDescendants = true
    menuScroll.ZIndex = 62
    menuScroll.Parent = row
    UI.addCorner(menuScroll, UI.metrics.controlRadius)
    local menuStroke = UI.addStroke(menuScroll, 1, 1)
    menuStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.regTheme(menuStroke, "border")
    UI.regTheme(menuScroll, "solidRow")
    UI.addPadding(menuScroll, 4, 5, 4, 5)

    local api = {
        quantityInputs = false,
        optionMeta = nil,
        row = row,
        trigger = trigger,
        menu = menuScroll,
        rowStroke = rowStroke,
        triggerStroke = triggerStroke,
        menuStroke = menuStroke,
        centerOptions = false,
        optionAlignment = nil,
    }

    local function pointInsideGuiObject(guiObj, point, margin)
        if not guiObj then
            return false
        end

        if not guiObj.Parent then
            return false
        end

        local position = guiObj.AbsolutePosition
        local size = guiObj.AbsoluteSize
        margin = margin or 0
        local left = position.X - margin
        local right = position.X + size.X + margin
        local top = position.Y - margin
        local bottom = position.Y + size.Y + margin

        if point.X < left then
            return false
        end

        if point.X > right then
            return false
        end

        if point.Y < top then
            return false
        end

        if point.Y > bottom then
            return false
        end

        return true
    end

    -- An open list is closed only by: picking an option, clicking its own
    -- trigger again, another dropdown opening, a page change, or the window
    -- closing. Pointer ownership is tracked only for the currently open menu.
    -- Movement is classified before an outside tap can close the menu; it never
    -- collapses the menu.
    local function disconnectPointerMoveConnection()
        local connection = api.pointerMoveConnection

        if not connection then
            return
        end

        api.pointerMoveConnection = nil

        UI.removeTrackedConnection(connection)

        pcall(function()
            connection:Disconnect()
        end)
    end

    local function connectPointerMoveConnection()
        if not pointerHover then
            return
        end

        if api.pointerMoveConnection then
            return
        end

        api.pointerMoveConnection = UI.trackConnection(Services.UserInputService.InputChanged:Connect(function(input)
            if State.dragActive then return end
            if input.UserInputType ~= Enum.UserInputType.MouseMovement then
                return
            end

            if api.recheckPointerHover then
                api.recheckPointerHover()
            end
        end))
    end

    local menuLayout = Instance.new("UIListLayout")
    menuLayout.SortOrder = Enum.SortOrder.LayoutOrder
    menuLayout.Padding = UDim.new(0, 3)
    menuLayout.Parent = menuScroll
    local menuSizeScheduled = false
    menuLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        if menuSizeScheduled then
            return
        end
        menuSizeScheduled = true
        task.defer(function()
            menuSizeScheduled = false
            UI.setCanvasSize(menuScroll, UDim2.new(0, 0, 0, UI.logicalLength(menuLayout.AbsoluteContentSize.Y) + 8))
        end)
    end)

    UI.trackConnection(menuScroll:GetPropertyChangedSignal("CanvasPosition"):Connect(function()
        if not pointerHover then
            return
        end

        if not open then
            return
        end

        if api.recheckPointerHover then
            api.recheckPointerHover()
        end
    end))

    local function ddTween(obj, time, props, dir)
        if not (obj and obj.Parent) then
            return nil
        end
        return UI.tween(obj, time, props, Enum.EasingStyle.Sine, dir or Enum.EasingDirection.Out)
    end

    function api.applyOpenVisual(animated)
        local isOpen = open == true
        local contentTransparent = UI.areaTransparent("Content")
        -- The trigger box is FROZEN across states. Background colour,
        -- background transparency, outline colour, outline transparency and
        -- chevron colour are the same open and closed; only the chevron
        -- rotation tells the two apart.
        local rowTransparency = UI.transparencyFor("row", "Content") or 0
        local menuStrokeTransparency = isOpen and UI.metrics.menuStroke or 1

        row.BackgroundColor3 = State.theme.panelInner
        row.BackgroundTransparency = rowTransparency
        trigger.BackgroundColor3 = State.theme.panelHover
        trigger.BackgroundTransparency = 0
        menuScroll.BackgroundColor3 = State.theme.panelInner
        menuScroll.BackgroundTransparency = contentTransparent and 0.06 or 0
        if rowStroke and rowStroke.Parent then
            rowStroke.Color = State.theme.border
            rowStroke.Transparency = UI.metrics.rowStroke
        end
        if triggerStroke and triggerStroke.Parent then
            triggerStroke.Color = State.theme.border
            triggerStroke.Transparency = UI.metrics.controlStroke
        end
        if menuStroke and menuStroke.Parent then
            menuStroke.Color = State.theme.border
        end

        if animated then
            ddTween(menuStroke, 0.11, { Transparency = menuStrokeTransparency })
        elseif menuStroke then
            menuStroke.Transparency = menuStrokeTransparency
        end
        if api.paintStaticSelection then
            api.paintStaticSelection()
        end
    end

    function api.isOpen()
        return open == true
    end

    local function popupHeight()
        if type(options) ~= "table" then
            return 0
        end
        return math.min(#options * (optionHeight + 3) + 8, touchLayout and 200 or MAX_DD_H)
    end

    local function buildItems()
        if type(options) ~= "table" then
            options = {}
        end
        menuLayout.VerticalAlignment = api.centerOptions
            and Enum.VerticalAlignment.Center or Enum.VerticalAlignment.Top
        for _, child in ipairs(menuScroll:GetChildren()) do
            if child:IsA("TextButton") then
                child:Destroy()
            end
        end
        UI.pruneRegistries()

        local refs = {}
        local currentRef = nil

        local function paint(ref, active)
            if not ref then
                return
            end

            if not ref.button then
                return
            end

            -- Hover is the ONLY filled state and it exists only while the
            -- pointer is really over the option. The selected option is marked
            -- by accent text plus a 2 px rail, never by a permanent blue bar.
            local c = State.theme
            local isSelected = ref == currentRef
            local bg = active and (c.optionHover or c.panelHover) or c.panelInner
            local tx = active and (c.optionHoverText or c.text)
                or (isSelected and (c.optionSelectedText or c.accent) or c.text)

            if ref.button.BackgroundColor3 ~= bg then
                ref.button.BackgroundColor3 = bg
            end
            local backgroundTransparency = active and 0.08
                or (UI.areaTransparent("Content") and 1 or 0)
            if ref.button.BackgroundTransparency ~= backgroundTransparency then
                ref.button.BackgroundTransparency = backgroundTransparency
            end

            if ref.rail then
                ref.rail.BackgroundColor3 = c.accent
                ref.rail.BackgroundTransparency = isSelected and 0 or 1
            end

            if ref.label and ref.label.TextColor3 ~= tx then
                ref.label.TextColor3 = tx
            end

            if ref.button.Text ~= "" and ref.button.TextColor3 ~= tx then
                ref.button.TextColor3 = tx
            end
            if ref.iconText then
                local iconColor = isSelected and c.accent or c.textSub
                if ref.iconText.TextColor3 ~= iconColor then
                    ref.iconText.TextColor3 = iconColor
                end
            end
        end

        local function paintStaticSelection()
            api.hoveredRef = nil

            for _, ref in ipairs(refs) do paint(ref, false) end
        end

        local function paintHoveredRef(targetRef)
            if State.dragActive then return end
            if not pointerHover then
                return
            end

            if api.hoveredRef == targetRef then
                return
            end

            api.hoveredRef = targetRef

            for _, ref in ipairs(refs) do
                local isActive = ref == targetRef
                paint(ref, isActive)
            end
        end

        local function hoveredRefFromMouse()
            if not pointerHover then
                return nil
            end

            local mousePosition = adjustedMousePosition()

            if not pointInsideGuiObject(menuScroll, mousePosition) then
                return nil
            end

            for _, ref in ipairs(refs) do
                if ref.button and ref.button.Parent then
                    local buttonCenter = ref.button.AbsolutePosition + (ref.button.AbsoluteSize * 0.5)

                    if pointInsideGuiObject(ref.button, mousePosition) then
                        return ref
                    end
                end
            end

            return nil
        end

        local function recheckPointerHover()
            if State.dragActive then return end
            if not pointerHover then
                return
            end

            if not open then
                return
            end

            if not menuScroll or not menuScroll.Parent then
                return
            end

            local mousePosition = adjustedMousePosition()

            if not pointInsideGuiObject(menuScroll, mousePosition) then
                paintStaticSelection()
                return
            end

            local hoveredRef = hoveredRefFromMouse()

            if hoveredRef then
                paintHoveredRef(hoveredRef)
                return
            end

            paintStaticSelection()
        end

        for i, opt in ipairs(options) do
            local meta = api.optionMeta and api.optionMeta[opt] or nil
            local richRow = meta ~= nil
            local withQuantity = api.quantityInputs and richRow and meta.quantityInput ~= false
            local selected = i == current
            local btn = Instance.new("TextButton")
            btn.Size = UDim2.new(1, 0, 0, optionHeight)
            btn.BackgroundColor3 = State.theme.panelInner
            btn.BackgroundTransparency = UI.areaTransparent("Content") and 1 or 0
            btn.BorderSizePixel = 0
            btn.Text = richRow and "" or opt
            btn.Font = State.uiFont
            btn.TextSize = State.uiFontSize
            btn.TextColor3 = selected
                and (State.theme.optionSelectedText or State.theme.accent)
                or State.theme.text
            btn.TextTransparency = 0
            btn.TextXAlignment = api.optionAlignment or Enum.TextXAlignment.Left
            btn.AutoButtonColor = false
            btn.ZIndex = 63
            btn.Parent = menuScroll
            UI.regFont(btn)
            UI.addCorner(btn, 4)
            UI.addPadding(btn, 0, 5, 0, 5)
            -- 2 px accent rail: the whole "selected" marker, shown instead of a
            -- permanent filled bar. Hidden (transparent) on every other option.
            local rail = Instance.new("Frame")
            rail.Name = "SelectedRail"
            rail.Size = UDim2.fromOffset(2, 12)
            rail.Position = UDim2.new(0, -3, 0.5, -6)
            rail.BackgroundColor3 = State.theme.accent
            rail.BackgroundTransparency = selected and 0 or 1
            rail.BorderSizePixel = 0
            rail.ZIndex = 64
            rail.Parent = btn
            UI.addCorner(rail, 1)

            local ref = {
                button = btn,
                meta = meta,
                rail = rail,
            }

            if i == current then
                currentRef = ref
            end

            local qtyBox
            if richRow then
                local leftInset = (meta.icon or meta.iconText) and 28 or 5
                if meta.icon then
                    local icon = Instance.new("ImageLabel")
                    icon.Size = UDim2.new(0, 18, 0, 18)
                    icon.Position = UDim2.new(0, 4, 0.5, -9)
                    icon.BackgroundTransparency = 1
                    icon.Image = meta.icon
                    icon.ScaleType = Enum.ScaleType.Fit
                    icon.ZIndex = 64
                    icon.Parent = btn
                elseif meta.iconText then
                    local iconText = Instance.new("TextLabel")
                    iconText.Size = UDim2.new(0, 18, 0, 18)
                    iconText.Position = UDim2.new(0, 4, 0.5, -9)
                    iconText.BackgroundTransparency = 1
                    iconText.Text = tostring(meta.iconText)
                    iconText.Font = State.uiFontStrong or State.uiFont
                    iconText.TextSize = State.uiFontSize
                    iconText.TextColor3 = selected
                        and (State.theme.optionSelectedText or State.theme.accent)
                        or State.theme.textSub
                    iconText.ZIndex = 64
                    iconText.Parent = btn
                    UI.regTheme(iconText, "sub")
                    UI.regFont(iconText, nil, true)
                    ref.iconText = iconText
                end
                local optLabel = Instance.new("TextLabel")
                optLabel.Size = UDim2.new(1, withQuantity and -(leftInset + 58) or -leftInset, 1, 0)
                optLabel.Position = UDim2.new(0, leftInset, 0, 0)
                optLabel.BackgroundTransparency = 1
                optLabel.Text = opt
                optLabel.Font = State.uiFont
                optLabel.TextSize = State.uiFontSize
                optLabel.TextColor3 = selected
                    and (State.theme.optionSelectedText or State.theme.accent)
                    or State.theme.text
                optLabel.TextXAlignment = Enum.TextXAlignment.Left
                optLabel.TextTruncate = Enum.TextTruncate.AtEnd
                optLabel.ZIndex = 64
                optLabel.Parent = btn
                ref.label = optLabel
                UI.regFont(optLabel)

                if withQuantity then
                    qtyBox = Instance.new("TextBox")
                    qtyBox.Size = UDim2.new(0, 44, 0, 17)
                    qtyBox.Position = UDim2.new(1, -47, 0.5, -8.5)
                    qtyBox.BackgroundColor3 = State.theme.panelInner
                    qtyBox.BorderSizePixel = 0
                    qtyBox.ClearTextOnFocus = false
                    -- The editable field is EMPTY and stays empty: no text, no
                    -- placeholder, no pre-filled number. An empty box never
                    -- means "1"; the minimum is applied only on a real entry.
                    qtyBox.Text = ""
                    qtyBox.PlaceholderText = ""
                    qtyBox.Font = State.uiFontStrong or State.uiFont
                    qtyBox.TextSize = 10
                    qtyBox.TextColor3 = State.theme.text
                    qtyBox.PlaceholderColor3 = State.theme.textSub
                    qtyBox.TextXAlignment = Enum.TextXAlignment.Center
                    qtyBox.ZIndex = 65
                    qtyBox.Parent = btn
                    ref.qtyBox = qtyBox
                    UI.addCorner(qtyBox, 4)
                    -- Neutral hairline from the palette border, one step firmer
                    -- than a row so the field reads as editable, never blue.
                    local qtyStroke = UI.addStroke(qtyBox, 0.45, 1)
                    qtyStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
                    UI.regTheme(qtyStroke, "border")
                    UI.regTheme(qtyBox, "solidRow")
                    UI.regTheme(qtyBox, "text")
                    UI.regFont(qtyBox, nil, true)
                    qtyBox.Focused:Connect(function()
                        -- Focus only firms up the same neutral outline.
                        qtyStroke.Color = State.theme.border
                        qtyStroke.Transparency = 0.15
                    end)
                    qtyBox.MouseEnter:Connect(function()
                        if State.dragActive then return end
                        paintHoveredRef(ref)
                    end)
                    qtyBox.FocusLost:Connect(function()
                        qtyStroke.Color = State.theme.border
                        qtyStroke.Transparency = 0.45
                        local raw = tonumber(qtyBox.Text)
                        if not raw or raw <= 0 then
                            qtyBox.Text = ""
                            if meta.key then
                                Settings.vendorQuantities[meta.key] = nil
                            end
                        else
                            local desired = math.max(1, math.floor(raw))
                            local maxQty = tonumber(meta.max)
                            if maxQty and desired > maxQty then
                                desired = maxQty
                                UI.showNotification("Merchant", "Only " .. tostring(maxQty) .. " available", 2.6)
                            end
                            qtyBox.Text = tostring(desired)
                            if meta.key then
                                Settings.vendorQuantities[meta.key] = desired
                            end
                        end
                        current = i
                        currentRef = ref
                        value.Text = opt
                        api.lastSelectedMeta = meta
                        if not pointerHover then
                            paintStaticSelection()
                        end
                        if callback then
                            callback(i, opt)
                        end
                    end)
                end
            end
            refs[#refs + 1] = ref
            btn.MouseEnter:Connect(function()
                if State.dragActive then return end
                paintHoveredRef(ref)
            end)
            btn.MouseLeave:Connect(function()
                if State.dragActive then return end
                if api.hoveredRef == ref then
                    recheckPointerHover()
                end
            end)
            local function selectOption(input)
                if not open or State.dragActive then return end
                if input and input.UserInputType == Enum.UserInputType.Touch then
                    local gesture = api.gesture
                    local point = Vector2.new(input.Position.X, input.Position.Y)
                    if gesture and not UI.gestureIsTap(gesture.start, point, gesture.at, tick(), gesture.moved) then return end
                    if not api.touchTapAllowed then return end
                elseif tick() < (api.suppressClickUntil or 0) then return end
                current = i
                currentRef = ref
                value.Text = opt
                api.lastSelectedMeta = meta
                if callback then
                    callback(i, opt)
                end
                api.close()
            end
            if withQuantity then
                local selectHit = Instance.new("TextButton")
                selectHit.Size = UDim2.new(1, -54, 1, 0)
                selectHit.BackgroundTransparency = 1
                selectHit.Text = ""
                selectHit.AutoButtonColor = false
                selectHit.ZIndex = 66
                selectHit.Parent = btn
                selectHit.MouseEnter:Connect(function()
                    if State.dragActive then return end
                    paintHoveredRef(ref)
                end)
                selectHit.Activated:Connect(selectOption)
            else
                btn.Activated:Connect(selectOption)
            end
        end
        api.hoverRefs = refs
        api.hoveredRef = nil
        api.paintStaticSelection = paintStaticSelection
        api.findHoveredRef = hoveredRefFromMouse
        api.recheckPointerHover = recheckPointerHover
        paintStaticSelection()
        UI.setCanvasSize(menuScroll, UDim2.new(0, 0, 0, (#options * (optionHeight + 3)) + 8))
    end

    function api.commitQuantityInputs()
        if not api.hoverRefs then
            return
        end

        for _, ref in ipairs(api.hoverRefs) do
            if ref.qtyBox and ref.qtyBox.Parent and ref.meta and ref.meta.key then
                local raw = tonumber(ref.qtyBox.Text)

                if raw and raw > 0 then
                    local desired = math.max(1, math.floor(raw))
                    local maxQty = tonumber(ref.meta.max)

                    if maxQty and desired > maxQty then
                        desired = maxQty
                    end

                    Settings.vendorQuantities[ref.meta.key] = desired
                    ref.qtyBox.Text = tostring(desired)
                else
                    Settings.vendorQuantities[ref.meta.key] = nil
                    ref.qtyBox.Text = ""
                end
            end
        end
    end

    function api.commitSelectedQuantity()
        if not api.hoverRefs or not Settings.vendorSelectedItemKey then
            return
        end

        for _, ref in ipairs(api.hoverRefs) do
            if ref.meta and ref.meta.key == Settings.vendorSelectedItemKey and ref.qtyBox and ref.qtyBox.Parent then
                local raw = tonumber(ref.qtyBox.Text)
                if raw and raw > 0 then
                    local desired = math.max(1, math.floor(raw))
                    local maxQty = tonumber(ref.meta.max)
                    if maxQty and desired > maxQty then
                        desired = maxQty
                    end
                    Settings.vendorQuantities[ref.meta.key] = desired
                    ref.qtyBox.Text = tostring(desired)
                else
                    Settings.vendorQuantities[ref.meta.key] = nil
                    ref.qtyBox.Text = ""
                end
                break
            end
        end
    end

    function api.bindGesture()
        api.gestureConnections = {}
        local function track(conn)
            api.gestureConnections[#api.gestureConnections + 1] = UI.trackConnection(conn)
        end
        track(Services.UserInputService.InputBegan:Connect(function(input)
            local kind = input.UserInputType
            if kind ~= Enum.UserInputType.Touch and kind ~= Enum.UserInputType.MouseButton1 then return end
            if api.gesture then
                api.gesture.moved = true
                api.touchTapAllowed = false
                return
            end
            local point = Vector2.new(input.Position.X, input.Position.Y)
            api.touchTapAllowed = kind == Enum.UserInputType.Touch
            api.gesture = { input = input, start = point, at = tick(), moved = false,
                outside = not pointInsideGuiObject(row, point) }
        end))
        track(Services.UserInputService.InputChanged:Connect(function(input)
            local gesture = api.gesture
            if not gesture then return end
            if input ~= gesture.input and input.UserInputType ~= Enum.UserInputType.MouseMovement then return end
            local point = Vector2.new(input.Position.X, input.Position.Y)
            if (point - gesture.start).Magnitude > 10 then
                gesture.moved = true
                api.touchTapAllowed = false
                api.suppressClickUntil = tick() + 0.5
            end
        end))
        track(Services.UserInputService.InputEnded:Connect(function(input)
            local gesture = api.gesture
            if not gesture or input ~= gesture.input then return end
            local point = Vector2.new(input.Position.X, input.Position.Y)
            local tap = UI.gestureIsTap(gesture.start, point, gesture.at, tick(), gesture.moved)
            api.touchTapAllowed = tap
            if not tap then api.suppressClickUntil = tick() + 0.5 end
            api.gesture = nil
            if tap and gesture.outside and not pointInsideGuiObject(row, point) then api.close() end
        end))
    end

    function api.open()
        if open then
            return
        end
        if State.openDropdown and State.openDropdown ~= api and State.openDropdown.close then
            State.openDropdown.close()
        end
        State.openDropdown = api
        open = true
        api.bindGesture()
        row.ZIndex = 60
        buildItems()
        connectPointerMoveConnection()
        api.applyOpenVisual(true)
        local h = popupHeight()
        ddTween(row, 0.16, { Size = UDim2.new(1, 0, 0, headerHeight + 4 + h) })
        ddTween(menuScroll, 0.16, { Size = UDim2.new(1, -12, 0, h) })
        ddTween(arrow, 0.14, { Rotation = 180 })
        if api.recheckPointerHover then
            api.recheckPointerHover()
        end
    end

    function api.close()
        if not open then
            return
        end
        open = false
        api.gesture = nil
        api.touchTapAllowed = false
        for _, conn in ipairs(api.gestureConnections or {}) do
            UI.removeTrackedConnection(conn)
            conn:Disconnect()
        end
        api.gestureConnections = nil
        disconnectPointerMoveConnection()
        api.hoveredRef = nil
        if State.openDropdown == api then
            State.openDropdown = nil
        end
        row.ZIndex = 40
        api.applyOpenVisual(true)
        ddTween(row, 0.14, { Size = UDim2.new(1, 0, 0, headerHeight) }, Enum.EasingDirection.InOut)
        ddTween(menuScroll, 0.14, { Size = UDim2.new(1, -12, 0, 0) }, Enum.EasingDirection.InOut)
        ddTween(arrow, 0.12, { Rotation = 0 }, Enum.EasingDirection.InOut)
    end

    function api.update(newOptions, newIndex)
        if State.dragActive then
            api.deferredOptions = newOptions or {}
            api.deferredIndex = newIndex
            UI.pendingDropdownUpdates[api] = true
            return
        end
        api.deferredOptions = nil
        api.deferredIndex = nil
        newOptions = newOptions or {}
        local newCurrent = math.clamp(newIndex or 1, 1, math.max(#newOptions, 1))
        local changed = #newOptions ~= #options or newCurrent ~= current

        if not changed then
            for i, opt in ipairs(newOptions) do
                if options[i] ~= opt then
                    changed = true
                    break
                end
            end
        end

        options = newOptions
        current = newCurrent
        if value and value.Parent then
            value.Text = options[current] or ""
        end

        if open and changed then
            buildItems()
            local h = popupHeight()
            ddTween(row, 0.12, { Size = UDim2.new(1, 0, 0, headerHeight + 4 + h) })
            ddTween(menuScroll, 0.12, { Size = UDim2.new(1, -12, 0, h) })
        end
    end

    function api.flushDeferredUpdate()
        local deferredOptions = api.deferredOptions
        if deferredOptions == nil then return end
        local deferredIndex = api.deferredIndex
        api.deferredOptions = nil
        api.deferredIndex = nil
        api.update(deferredOptions, deferredIndex)
    end

    trigger.Activated:Connect(function()
        if open then
            api.close()
        else
            api.open()
        end
    end)
    return row, api
end

function UI.createNumber(parent, title, default, minVal, maxVal, callback)
    local row = UI.rowBase(parent, "Content", 28)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -82, 1, 0)
    label.Position = UDim2.new(0, 8, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = title
    label.Font = State.uiFont
    label.TextSize = State.uiFontSize
    label.TextColor3 = State.theme.text
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = row
    UI.regTheme(label, "text")
    UI.regFont(label)

    local box = Instance.new("TextBox")
    box.Size = UDim2.new(0, 62, 0, 20)
    box.Position = UDim2.new(1, -70, 0.5, -10)
    box.BackgroundColor3 = State.theme.panelHover
    box.BorderSizePixel = 0
    box.Text = tostring(default)
    box.PlaceholderText = tostring(minVal) .. "-" .. tostring(maxVal)
    box.Font = Enum.Font.GothamBold
    box.TextSize = 11
    box.TextColor3 = State.theme.text
    box.Parent = row
    UI.addCorner(box, UI.metrics.controlRadius)
    UI.addStroke(box, UI.metrics.controlStroke, UI.metrics.controlThickness)
    UI.regTheme(box, "hover", "Content")
    UI.regTheme(box, "text")
    UI.regFont(box, 11, true)
    local lastValid = default
    box.FocusLost:Connect(function()
        local n = tonumber(box.Text)
        if not n then
            box.Text = tostring(lastValid)
            return
        end
        n = math.clamp(math.floor(n), minVal, maxVal)
        lastValid = n
        box.Text = tostring(n)
        if callback then
            callback(n)
        end
    end)
    return row
end

-- =========================== DATA-ONLY DIAGNOSTICS ===========================
-- Producers only update this bounded buffer; Home has no visual log renderer.

function UI.log(text, tag, level)
    if type(text) ~= "string" or text == "" then return end
    if level ~= "WARN" and level ~= "ERROR" and level ~= "DEBUG" then level = "INFO" end
    if level == "DEBUG" and not Settings.perfDiag then return end
    tag = tag or text:match("^%[(%a+)") or "Info"
    local buf = UI.logBuf
    local last = buf[#buf]
    if last and last.raw == text and last.level == level then
        -- Collapse identical consecutive lines into one "(xN)" row instead of spam.
        last.count = (last.count or 1) + 1
        last.t = os.time()
    else
        buf[#buf + 1] = { raw = text, tag = tag, level = level, t = os.time(), count = 1 }
        if #buf > 100 then
            table.remove(buf, 1)
        end
    end
end

-- Compatibility no-op for gameplay call sites; the former counters had no UI
-- reader and only allocated/concatenated telemetry strings every five seconds.
function UI.bumpActionCounter() end

function UI.createPage(name)
    local page = Instance.new("ScrollingFrame")
    page.Name = name
    page.Size = UDim2.new(1, 0, 1, 0)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 0
    page.ScrollBarImageTransparency = 1
    page.ScrollingDirection = Enum.ScrollingDirection.Y
    page.ClipsDescendants = true
    page.Visible = false
    page.Parent = UI.content
    UI.addPadding(page, 8, 10, 8, 10)
    local layout = Instance.new("UIListLayout")
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Padding = UDim.new(0, 5)
    layout.Parent = page
    local pageSizeScheduled = false
    layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        if pageSizeScheduled then
            return
        end
        pageSizeScheduled = true
        task.defer(function()
            pageSizeScheduled = false
            UI.setCanvasSize(page, UDim2.new(0, 0, 0, UI.logicalLength(layout.AbsoluteContentSize.Y) + 16))
        end)
    end)
    UI.pages[name] = page
    return page
end

function UI.switchPage(name)
    if State.dragActive then
        UI.pendingPageSwitch = name
        return
    end
    if State.openDropdown and State.openDropdown.close then
        State.openDropdown.close()
    end
    if State.activePage == name then
        UI.setSidebarCollapsed(not State.sbCollapsed, true)
        return
    end

    if UI.releasePreviewScroll then UI.releasePreviewScroll() end
    State.activePage = name
    for pageName, page in pairs(UI.pages) do
        page.Visible = pageName == name
        if page.Visible then
            page.CanvasPosition = Vector2.new(0, 0)
        end
    end
    UI.paintTabs()
    -- Deferred heavy content is built on first sight of its page, not at boot.
    if name == "Misc" and UI.buildObbyPreviewWhenShown then
        task.defer(function()
            if State.closed or State.activePage ~= "Misc" then return end
            UI.buildObbyPreviewWhenShown()
        end)
    end
    if name == "Stats" and Stats.requestRefresh then
        Stats.requestRefresh("page")
    end
end

function UI.createTab(name, iconId)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, UI.metrics.tabHeight)
    btn.Position = UDim2.new(0, 0, 0, 0)
    btn.BackgroundColor3 = State.theme.panelHover
    btn.BackgroundTransparency = 1
    btn.BorderSizePixel = 0
    btn.Text = ""
    btn.AutoButtonColor = false
    btn.Parent = UI.sidebar
    UI.addCorner(btn, UI.metrics.controlRadius)

    -- The selected state belongs to the fixed icon cell, not to the whole row.
    -- Keeping this 20px square centered on the immutable 32px rail makes the
    -- collapsed state compact without moving either the icon or the label.
    local activeHighlight = Instance.new("Frame")
    activeHighlight.Size = UDim2.fromOffset(18, 18)
    activeHighlight.AnchorPoint = Vector2.new(0.5, 0.5)
    activeHighlight.Position = UDim2.new(0, ICON_RAIL_WIDTH / 2, 0.5, 0)
    activeHighlight.BackgroundColor3 = State.theme.panelHover
    activeHighlight.BackgroundTransparency = 1
    activeHighlight.BorderSizePixel = 0
    activeHighlight.ZIndex = 1
    activeHighlight.Parent = btn
    UI.addCorner(activeHighlight, UI.metrics.controlRadius)

    local indicator = Instance.new("Frame")
    indicator.Size = UDim2.new(0, 2, 0, 10)
    indicator.AnchorPoint = Vector2.new(0, 0.5)
    indicator.Position = UDim2.new(0, 2, 0.5, 0)
    indicator.BackgroundColor3 = State.theme.accent
    indicator.BackgroundTransparency = 1
    indicator.BorderSizePixel = 0
    indicator.ZIndex = 2
    indicator.Parent = btn
    UI.addCorner(indicator, UI.metrics.indicatorRadius)
    UI.regTheme(indicator, "accent")

    -- Fixed 32px icon rail. Every asset uses the same mathematical cell: the
    -- 14px icon stays centered at x=16 in both sidebar states (left edge x=9),
    -- with no per-icon optical correction.
    local iconSlot = Instance.new("Frame")
    iconSlot.Size = UDim2.new(0, ICON_RAIL_WIDTH, 1, 0)
    iconSlot.Position = UDim2.fromOffset(0, 0)
    iconSlot.BackgroundTransparency = 1
    iconSlot.BorderSizePixel = 0
    iconSlot.Parent = btn

    local icon = Instance.new("ImageLabel")
    icon.BackgroundTransparency = 1
    icon.Size = UDim2.fromOffset(UI.metrics.iconSize, UI.metrics.iconSize)
    icon.AnchorPoint = Vector2.new(0.5, 0.5)
    icon.Position = UDim2.new(0.5, 0, 0.5, 0)
    icon.Image = iconId
    icon.ImageColor3 = State.theme.textSub
    icon.ScaleType = Enum.ScaleType.Fit
    icon.ZIndex = 2
    icon.Parent = iconSlot

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -30, 1, 0)
    label.Position = UDim2.fromOffset(28, 0)
    label.BackgroundTransparency = 1
    label.Text = name
    label.Font = State.uiFont
    label.TextSize = 11
    label.TextColor3 = State.theme.textSub
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextTruncate = Enum.TextTruncate.AtEnd
    label.Parent = btn
    UI.regFont(label, 11)

    UI.tabs[name] = { button = btn, activeHighlight = activeHighlight, icon = icon,
        iconSlot = iconSlot, label = label, indicator = indicator }
    btn.MouseEnter:Connect(function()
        if State.dragActive then return end
        if State.activePage ~= name then
            UI.tween(btn, UI.metrics.hoverTime, { BackgroundTransparency = 0.6 })
        end
    end)
    btn.MouseLeave:Connect(function()
        if State.dragActive then return end
        if State.activePage ~= name then
            UI.tween(btn, UI.metrics.hoverTime, { BackgroundTransparency = 1 })
        end
    end)
    btn.MouseButton1Click:Connect(function()
        UI.switchPage(name)
    end)
end

function UI.bootError(err)
    local screen = Instance.new("ScreenGui")
    screen.Name = GUI_NAME
    screen.ResetOnSpawn = false
    screen.IgnoreGuiInset = true
    screen.DisplayOrder = 999
    UI.parentScreen(screen)

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 460, 0, 130)
    frame.Position = UDim2.new(0.5, -230, 0.5, -65)
    frame.BackgroundColor3 = rgb(245, 246, 250)
    frame.BorderSizePixel = 0
    frame.Parent = screen
    UI.addCorner(frame, 12)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -24, 1, -24)
    label.Position = UDim2.new(0, 12, 0, 12)
    label.BackgroundTransparency = 1
    label.Text = SCRIPT_NAME .. " boot error:\n" .. tostring(err):sub(1, 260)
    label.Font = Enum.Font.GothamMedium
    label.TextSize = 12
    label.TextWrapped = true
    label.TextColor3 = rgb(35, 35, 42)
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextYAlignment = Enum.TextYAlignment.Top
    label.Parent = frame
    UI.regFont(label, 12, true)
end

function UI.getViewportSize()
    local camera = Services.Workspace.CurrentCamera
    local viewport = camera and camera.ViewportSize or nil
    if viewport and viewport.X > 0 and viewport.Y > 0 then
        return viewport
    end
    local screen = UI.screen
    local ok, size = pcall(function() return screen and screen.AbsoluteSize end)
    if ok and size and size.X > 0 and size.Y > 0 then
        return size
    end
    return Vector2.new(WIN_W + 16, WIN_H + 16)
end

local function getConfiguredWindowSize()
    local viewport = UI.getViewportSize()
    local requested = math.clamp(tonumber(Settings.uiSize) or 10, 1, 20) / 10
    -- One uniform scale: text, icons, hit targets and spacing grow together.
    -- Preserve the design aspect ratio; clamp only to the real screen bounds.
    local width, height = WIN_W, WIN_H
    if Services.UserInputService.TouchEnabled then
        width = math.min(WIN_W, math.max(280, (viewport.X - 16) / requested))
        height = math.min(WIN_H, math.max(180, (viewport.Y - 16) / requested))
    end
    local fit = math.min(math.max(1, viewport.X - 16) / width,
        math.max(1, viewport.Y - 16) / height)
    UI.baseScale = math.min(requested, fit)
    return width, height
end

-- Restore button placement. Top centre until the user drags it somewhere;
-- that spot is kept as a fraction of the screen (Settings.restorePillPos),
-- so a resize or another resolution keeps it in the same area, and it is
-- always clamped fully on screen, below the Roblox top bar.
function UI.placeRestorePill(point, remember)
    local pill, screen = UI.minimizePill, UI.screen
    if not (pill and screen) then return end
    local screenSize = screen.AbsoluteSize
    if screenSize.X <= 0 or screenSize.Y <= 0 then return end
    local size = pill.AbsoluteSize
    local inset = Services.GuiService:GetGuiInset()
    local half = size.X * 0.5
    local minY = math.max(4, inset.Y + 4) - screen.AbsolutePosition.Y
    local x = math.clamp(point.X, half + 4, math.max(half + 4, screenSize.X - half - 4))
    local y = math.clamp(point.Y, minY, math.max(minY, screenSize.Y - size.Y - 4))
    pill.Position = UDim2.fromOffset(x, y)
    if remember then
        Settings.restorePillPos = { x = x / screenSize.X, y = y / screenSize.Y }
    end
end

function UI.positionRestoreButton()
    if not UI.minimizePill then return end
    local saved = Settings.restorePillPos
    local screenSize = UI.screen and UI.screen.AbsoluteSize
    if type(saved) == "table" and tonumber(saved.x) and tonumber(saved.y)
        and screenSize and screenSize.X > 0 and screenSize.Y > 0 then
        UI.placeRestorePill(Vector2.new(tonumber(saved.x) * screenSize.X,
            tonumber(saved.y) * screenSize.Y), false)
        return
    end
    local inset = Services.GuiService:GetGuiInset()
    local origin = UI.screen and UI.screen.AbsolutePosition.Y or 0
    UI.minimizePill.Position = UDim2.new(0.5, 0, 0, math.max(8, inset.Y + 8) - origin)
end

-- Drag the restore button anywhere. A press that moves less than a few
-- pixels is still a click and restores the window; a real drag only moves
-- the button (the click that follows it is swallowed) and saves the spot.
UI.RESTORE_DRAG_THRESHOLD = 6

function UI.enableRestorePillDrag(pill)
    if not pill then return end
    pill.InputBegan:Connect(function(input) UI.beginRestorePillDrag(pill, input) end)
end

function UI.beginRestorePillDrag(pill, input)
    local kind = input.UserInputType
    if kind ~= Enum.UserInputType.MouseButton1 and kind ~= Enum.UserInputType.Touch then return end
    UI.restorePillDragged = false
    local screen = UI.screen
    if UI.restorePillDrag or not pill.Visible or not (screen and screen.Parent) then return end
    local drag = {
        input = input,
        touch = kind == Enum.UserInputType.Touch,
        startMouse = Vector2.new(input.Position.X, input.Position.Y),
        startPoint = pill.AbsolutePosition - screen.AbsolutePosition
            + Vector2.new(pill.AbsoluteSize.X * 0.5, 0),
        moved = false,
    }
    UI.restorePillDrag = drag
    drag.move = UI.trackConnection(Services.UserInputService.InputChanged:Connect(UI.moveRestorePillDrag))
    drag.finish = UI.trackConnection(Services.UserInputService.InputEnded:Connect(UI.finishRestorePillDrag))
end

function UI.moveRestorePillDrag(changed)
    local drag = UI.restorePillDrag
    if not drag then return end
    if drag.touch then
        if changed ~= drag.input then return end
    elseif changed.UserInputType ~= Enum.UserInputType.MouseMovement then
        return
    end
    local delta = Vector2.new(changed.Position.X, changed.Position.Y) - drag.startMouse
    if not drag.moved then
        if delta.Magnitude < UI.RESTORE_DRAG_THRESHOLD then return end
        drag.moved = true
        UI.restorePillDragged = true
    end
    UI.placeRestorePill(drag.startPoint + delta, true)
end

function UI.finishRestorePillDrag(ended)
    local drag = UI.restorePillDrag
    if not drag then return end
    if ended == drag.input
        or (not drag.touch and ended.UserInputType == Enum.UserInputType.MouseButton1) then
        UI.endRestorePillDrag()
    end
end

function UI.endRestorePillDrag()
    local drag = UI.restorePillDrag
    UI.restorePillDrag = nil
    if not drag then return end
    for _, field in ipairs({ "move", "finish" }) do
        local connection = drag[field]
        drag[field] = nil
        if connection then
            UI.removeTrackedConnection(connection)
            pcall(function() connection:Disconnect() end)
        end
    end
    if drag.moved and Stats.saveSettings then Stats.saveSettings() end
end

function UI.applyViewportFit(recenter)
    UI.positionRestoreButton()
    local main = UI.main
    if not (main and main.Parent) then return end
    if UI.windowClosing then return end
    if State.dragActive or UI.minimizing then
        UI.viewportFitDirty = true
        return
    end

    local viewport = UI.getViewportSize()
    local width, height
    if State.windowFullscreen then
        width = math.max(1, math.floor(viewport.X * 0.85))
        height = math.max(1, math.floor(viewport.Y * 0.85))
    else
        width, height = getConfiguredWindowSize()
    end
    if State.windowFullscreen then
        getConfiguredWindowSize()
        width, height = width / UI.baseScale, height / UI.baseScale
    end
    if UI.windowAnimating and UI.finishWindowAnimationForDrag then UI.finishWindowAnimationForDrag() end
    main.Size = UDim2.fromOffset(width, height)
    UI.windowScale.Scale = UI.baseScale or 1
    width, height = width * UI.windowScale.Scale, height * UI.windowScale.Scale

    if recenter or Services.UserInputService.TouchEnabled then
        main.Position = UDim2.new(0.5, -width / 2, 0.5, -height / 2)
    else
        local absolute = main.AbsolutePosition
        local position = main.Position
        local rootOrigin = absolute - Vector2.new(
            viewport.X * position.X.Scale + position.X.Offset,
            viewport.Y * position.Y.Scale + position.Y.Offset
        )
        local targetX = math.clamp(absolute.X, 0, math.max(0, viewport.X - width))
        local targetY = math.clamp(absolute.Y, 0, math.max(0, viewport.Y - height))
        main.Position = UDim2.fromOffset(targetX - rootOrigin.X, targetY - rootOrigin.Y)
    end

    if not State.windowFullscreen and width < 500 and not State.sbCollapsed then
        UI.setSidebarCollapsed(true, false)
    end
    if UI.infoBox and UI.infoBox.Parent then UI.applyInfoSize(false) end
    -- Toasts follow the window: already-open ones are resized and re-stacked.
    if #UI.notifications > 0 then UI.restackNotifications(true) end
end

function UI.addCloseGlyph(button, size)
    button.Text = ""
    for _, rotation in ipairs({45, -45}) do
        local line = Instance.new("Frame")
        line.Name = "CloseStroke"
        line.AnchorPoint = Vector2.new(0.5, 0.5)
        line.Position = UDim2.fromScale(0.5, 0.5)
        line.Size = UDim2.fromOffset(size or 11, 2)
        line.Rotation = rotation
        line.BackgroundColor3 = State.theme.text
        line.BorderSizePixel = 0
        line.ZIndex = button.ZIndex + 1
        line.Parent = button
        UI.addCorner(line, 1)
        UI.regTheme(line, "subLine")
    end
end

function UI.createShell()
    pcall(function()
        local holder = gethui and gethui() or Services.CoreGui
        for _, guiName in ipairs({ GUI_NAME, LEGACY_GUI_NAME }) do
            local old = holder:FindFirstChild(guiName)
            if old then
                old:Destroy()
            end
        end
    end)
    pcall(function()
        if PlayerGui then
            for _, guiName in ipairs({ GUI_NAME, LEGACY_GUI_NAME }) do
                local old = PlayerGui:FindFirstChild(guiName)
                if old then
                    old:Destroy()
                end
            end
        end
    end)

    UI.screen = Instance.new("ScreenGui")
    UI.screen.Name = GUI_NAME
    UI.screen.ResetOnSpawn = false
    UI.screen.IgnoreGuiInset = true
    UI.screen.DisplayOrder = 999
    UI.screen.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    UI.parentScreen(UI.screen)
    -- One registry for every present and future text object. Dynamic dropdown,
    -- notification and Info labels therefore inherit the selected family too.
    UI.trackConnection(UI.screen.DescendantAdded:Connect(function(inst)
        if not (inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox")) then return end
        if State.dragActive then
            UI.fontDirty = true
            return
        end
        UI.regFont(inst)
    end))

    UI.main = Instance.new("CanvasGroup")
    UI.main.Name = "Main"
    local _iW, _iH = getConfiguredWindowSize()
    UI.main.Size = UDim2.new(0, _iW, 0, _iH)
    UI.main.Position = UDim2.new(0.5, -_iW * UI.baseScale / 2, 0.5, -_iH * UI.baseScale / 2)
    UI.main.BackgroundColor3 = State.theme.bg
    UI.main.BorderSizePixel = 0
    UI.main.Active = true
    UI.main.Draggable = false
    UI.main.Visible = false
    UI.main.Parent = UI.screen
    UI.addCorner(UI.main, UI.metrics.outerRadius)
    local mainStroke = UI.addStroke(UI.main, UI.metrics.outerStroke, UI.metrics.outerThickness)
    mainStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.regTheme(UI.main, "main")

    UI.windowScale = Instance.new("UIScale")
    UI.windowScale.Scale = UI.baseScale or 1
    UI.windowScale.Parent = UI.main

    UI.clip = Instance.new("Frame")
    UI.clip.Size = UDim2.new(1, 0, 1, 0)
    UI.clip.BackgroundTransparency = 1
    UI.clip.ClipsDescendants = true
    UI.clip.Parent = UI.main
    UI.addCorner(UI.clip, UI.metrics.outerRadius)

    local titlebar = Instance.new("TextButton")
    titlebar.Name = "WindowDragHandle"
    titlebar.Text = ""
    titlebar.AutoButtonColor = false
    titlebar.ZIndex = 10
    UI.titlebar = titlebar
    titlebar.Size = UDim2.new(1, 0, 0, TITLEBAR_H)
    titlebar.BackgroundTransparency = 1
    titlebar.Parent = UI.clip

    local function dot(x, role)
        local touch = Services.UserInputService.TouchEnabled
        local hitSize = touch and 28 or 9
        local b = Instance.new("TextButton")
        b.Size = UDim2.fromOffset(hitSize, hitSize)
        b.Position = UDim2.new(0, touch and (6 + (x - 10) / 11 * 30) or x, 0.5, -hitSize / 2)
        b.BackgroundColor3 = State.theme[role]
        b.BackgroundTransparency = touch and 1 or 0
        b.BorderSizePixel = 0
        b.Text = ""
        b.AutoButtonColor = false
        b.Parent = titlebar
        local visual = b
        if touch then
            visual = Instance.new("Frame")
            visual.Size = UDim2.fromOffset(9, 9)
            visual.Position = UDim2.new(0.5, -4.5, 0.5, -4.5)
            visual.BackgroundColor3 = State.theme[role]
            visual.BorderSizePixel = 0
            visual.Parent = b
        end
        UI.addCorner(visual, 5)
        UI.regTheme(visual, role)
        return b
    end

    -- Compact but still comfortably separated and clickable.
    local closeBtn = dot(10, "tlRed")
    local minBtn = dot(21, "tlYellow")
    local maxBtn = dot(32, "tlGreen")
    closeBtn.Name, minBtn.Name, maxBtn.Name = "CloseWindow", "MinimizeWindow", "MaximizeWindow"
    UI.closeWindowButton, UI.minimizeWindowButton = closeBtn, minBtn


    UI.sidebar = Instance.new("Frame")
    UI.sidebar.Size = UDim2.new(0, SIDE_EXP, 1, -(TITLEBAR_H + TOP_MARGIN + MARGIN))
    UI.sidebar.Position = UDim2.new(0, MARGIN, 0, TITLEBAR_H + TOP_MARGIN)
    UI.sidebar.BackgroundColor3 = State.theme.panel
    UI.sidebar.BorderSizePixel = 0
    UI.sidebar.ClipsDescendants = true
    UI.sidebar.Parent = UI.clip
    UI.addCorner(UI.sidebar, UI.metrics.panelRadius)
    local sidebarStroke = UI.addStroke(UI.sidebar, UI.metrics.panelStroke, UI.metrics.panelThickness)
    sidebarStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.addPadding(UI.sidebar, 6, 0, 6, 0)
    UI.regTheme(UI.sidebar, "panel", "Sidebar")

    local sideLayout = Instance.new("UIListLayout")
    sideLayout.Padding = UDim.new(0, 3)
    sideLayout.SortOrder = Enum.SortOrder.LayoutOrder
    sideLayout.Parent = UI.sidebar

    UI.content = Instance.new("Frame")
    UI.content.Size = UDim2.new(1, -(SIDE_EXP + MARGIN + GAP + MARGIN), 1, -(TITLEBAR_H + TOP_MARGIN + MARGIN))
    UI.content.Position = UDim2.new(0, MARGIN + SIDE_EXP + GAP, 0, TITLEBAR_H + TOP_MARGIN)
    UI.content.BackgroundColor3 = State.theme.panel
    UI.content.BorderSizePixel = 0
    UI.content.ClipsDescendants = true
    UI.content.Parent = UI.clip
    UI.addCorner(UI.content, UI.metrics.panelRadius)
    local contentStroke = UI.addStroke(UI.content, UI.metrics.panelStroke, UI.metrics.panelThickness)
    contentStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.regTheme(UI.content, "panel", "Content")

    local function offsetPosition(position, dx, dy)
        return UDim2.new(position.X.Scale, position.X.Offset + (dx or 0),
            position.Y.Scale, position.Y.Offset + (dy or 0))
    end

    local function ensureAnimationShade()
        local shade = UI.animationShade
        if shade and shade.Parent then return shade end
        shade = Instance.new("Frame")
        shade.Name = "WindowTransition"
        shade.Size = UDim2.fromScale(1, 1)
        shade.BackgroundColor3 = State.theme.bg
        shade.BackgroundTransparency = 1
        shade.BorderSizePixel = 0
        shade.ZIndex = 2000
        shade.Parent = UI.clip
        UI.addCorner(shade, UI.metrics.outerRadius)
        UI.animationShade = shade
        return shade
    end

    local function onTweenCompleted(tweenObject, callback)
        if not tweenObject then
            callback()
            return
        end
        local connection
        connection = tweenObject.Completed:Connect(function(playbackState)
            if connection then
                UI.removeTrackedConnection(connection)
                pcall(function() connection:Disconnect() end)
                connection = nil
            end
            if playbackState == Enum.PlaybackState.Completed then callback() end
        end)
        UI.trackConnection(connection)
    end
    UI.onTweenCompleted = onTweenCompleted

    UI.finishWindowAnimationForDrag = function()
        UI.windowAnimationSerial = (UI.windowAnimationSerial or 0) + 1
        if UI.infoAnimating then
            UI.infoAnimationSerial = (UI.infoAnimationSerial or 0) + 1
            UI.infoAnimating = false
        end
        local mainGoals = UI.activeTweenGoalsByObject[UI.main] or UI.openingFinalGoals
        for _, object in ipairs({ UI.main, UI.windowScale, UI.animationShade }) do
            local tweenObject = object and UI.activeTweensByObject[object]
            if tweenObject then pcall(function() tweenObject:Cancel() end) end
            if object then
                UI.activeTweensByObject[object] = nil
                UI.activeTweenGoalsByObject[object] = nil
            end
        end
        -- A drag that begins during the opening snaps the root straight to its
        -- final shell; no child receives an animation of its own, and Position
        -- is deliberately left where the drag wants it.
        if UI.main and UI.main.Parent and mainGoals then
            for _, property in ipairs({ "Size", "BackgroundTransparency", "GroupTransparency" }) do
                local value = mainGoals[property]
                if value ~= nil and UI.main[property] ~= value then UI.main[property] = value end
            end
        end
        UI.openingFinalGoals = nil
        if UI.main and UI.main.Parent then UI.main.GroupTransparency = 0 end
        if UI.windowScale then UI.windowScale.Scale = UI.baseScale or 1 end
        if UI.animationShade and UI.animationShade.Parent then UI.animationShade:Destroy() end
        if UI.transitionBlocker and UI.transitionBlocker.Parent then UI.transitionBlocker:Destroy() end
        UI.animationShade = nil
        UI.transitionBlocker = nil
        UI.windowAnimating = false
    end

    UI.playOpeningAnimation = function(finalPosition)
        if not (UI.main and UI.main.Parent) then return end
        UI.finishWindowAnimationForDrag()
        UI.windowAnimationSerial = (UI.windowAnimationSerial or 0) + 1
        local serial = UI.windowAnimationSerial
        UI.windowAnimating = true
        local scale = UI.baseScale or 1
        local goals = { Position = finalPosition, GroupTransparency = 0 }
        UI.openingFinalGoals = goals
        UI.main.Position = offsetPosition(finalPosition, UI.main.Size.X.Offset * scale * 0.02,
            UI.main.Size.Y.Offset * scale * 0.02 + 8)
        UI.windowScale.Scale = scale * 0.96
        UI.main.GroupTransparency = 1
        UI.main.Visible = true
        UI.tween(UI.windowScale, 0.28, {Scale = scale}, Enum.EasingStyle.Quint)
        local tween = UI.tween(UI.main, 0.28, goals, Enum.EasingStyle.Quint)
        onTweenCompleted(tween, function()
            if serial ~= UI.windowAnimationSerial then return end
            UI.windowAnimating = false
            UI.openingFinalGoals = nil
        end)
    end

    -- ====================== TITLEBAR DRAG (PC mouse) ======================
    -- One MouseMovement InputChanged callback is the only Position writer while
    -- dragging. There is deliberately no clamp, smoothing or render-step target.
    titlebar.Active = true
    local DragController = {
        active = false,
        input = nil,
        grabOffset = nil,
        parentOrigin = nil,
        anchorOffset = nil,
        cachedViewport = nil,
        cachedSize = nil,
        generation = 0,
        inputEndConnection = nil,
    }

    local function pointOverButton(btn, position)
        if not (btn and btn.Parent) then return false end
        local topLeft = btn.AbsolutePosition
        local size = btn.AbsoluteSize
        return position.X >= topLeft.X
            and position.X <= topLeft.X + size.X
            and position.Y >= topLeft.Y
            and position.Y <= topLeft.Y + size.Y
    end

    local function disconnectDragConnection(field)
        local connection = DragController[field]
        DragController[field] = nil
        if connection then
            UI.removeTrackedConnection(connection)
            pcall(function() connection:Disconnect() end)
        end
    end



    local function stopDrag()
        local perfStarted = Settings.perfDiag and os.clock() or nil
        local wasActive = DragController.active or State.dragActive
        DragController.pendingPosition = nil
        DragController.generation = DragController.generation + 1
        DragController.active = false
        State.dragActive = false
        disconnectDragConnection("inputEndConnection")
        DragController.input = nil
        DragController.grabOffset = nil
        DragController.parentOrigin = nil
        DragController.anchorOffset = nil
        DragController.cachedViewport = nil
        DragController.cachedSize = nil
        if not wasActive then return end
        UI.flushDeferredAfterDrag()
        if perfStarted then State.perfRecord("dragEnd", os.clock() - perfStarted) end
    end

    local function cleanupDrag()
        stopDrag()
    end
    DragController.stop = stopDrag
    State.dragStop = cleanupDrag

    UI.trackConnection(titlebar.InputBegan:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.MouseButton1
            or not Services.UserInputService.MouseEnabled then
            return
        end
        if DragController.active or State.dragActive or UI.minimizing or UI.windowClosing then return end
        -- A drag started inside the Obby preview viewport owns the pointer:
        -- it rotates the course and must never move the window.
        if State.viewportInteracting then return end

        -- The grab point comes from the press event itself, in the same space as
        -- AbsolutePosition (verified in-client), so the traffic-light hit test
        -- and the grab offset cannot disagree by an inset.
        local rawMouse = Vector2.new(input.Position.X, input.Position.Y)
        if pointOverButton(closeBtn, rawMouse)
            or pointOverButton(minBtn, rawMouse)
            or pointOverButton(maxBtn, rawMouse) then
            return
        end

        local perfStarted = Settings.perfDiag and os.clock() or nil
        if UI.finishWindowAnimationForDrag then UI.finishWindowAnimationForDrag() end
        UI.dragFlushStage = nil
        local pendingMainProps = UI.pendingVisualProps and UI.pendingVisualProps[UI.main]
        if pendingMainProps then pendingMainProps.Position = nil end

        local absolute = UI.main.AbsolutePosition
        local size = UI.main.AbsoluteSize
        local position = UI.main.Position
        local parentSize = UI.screen and UI.screen.AbsoluteSize or nil
        if not parentSize or parentSize.X <= 0 or parentSize.Y <= 0 then
            parentSize = UI.getViewportSize()
        end
        local localAnchorPosition = Vector2.new(
            parentSize.X * position.X.Scale + position.X.Offset,
            parentSize.Y * position.Y.Scale + position.Y.Offset
        )
        local anchorPoint = UI.main.AnchorPoint
        local anchorOffset = Vector2.new(anchorPoint.X * size.X, anchorPoint.Y * size.Y)
        local localTopLeft = localAnchorPosition - anchorOffset
        local grabOffset = rawMouse - absolute
        local parentOrigin = absolute - localTopLeft

        DragController.generation = DragController.generation + 1
        DragController.active = true
        DragController.input = input
        DragController.grabOffset = grabOffset
        DragController.parentOrigin = parentOrigin
        DragController.anchorOffset = anchorOffset
        DragController.cachedViewport = UI.getViewportSize()
        DragController.cachedSize = size
        State.dragActive = true

        -- Freeze already-running child tweens without applying visual goals in the
        -- grab frame. Goals are data-only and are flushed in ordered stages later.
        UI.cancelActiveTweenSnapshot(true)
        DragController.inputEndConnection = UI.trackConnection(
            input:GetPropertyChangedSignal("UserInputState"):Connect(function()
                if input.UserInputState == Enum.UserInputState.End then stopDrag() end
            end)
        )
        if perfStarted then State.perfRecord("dragBegin", os.clock() - perfStarted) end
    end))
    UI.trackConnection(Services.UserInputService.InputChanged:Connect(function(changedInput)
        if changedInput.UserInputType ~= Enum.UserInputType.MouseMovement
            or not DragController.active or not State.dragActive
            or not DragController.grabOffset or not DragController.parentOrigin
            or not (UI.main and UI.main.Parent) then
            return
        end
        -- Freshest sample available: the position carried by this very event,
        -- not a second poll taken afterwards. Same space as the grab point.
        local currentMouse = Vector2.new(changedInput.Position.X, changedInput.Position.Y)
        local desiredAbsolute = currentMouse - DragController.grabOffset
        local viewport, size = DragController.cachedViewport, DragController.cachedSize
        desiredAbsolute = Vector2.new(
            math.clamp(desiredAbsolute.X, 0, math.max(0, viewport.X - size.X)),
            math.clamp(desiredAbsolute.Y, 0, math.max(0, viewport.Y - size.Y)))
        local anchorOffset = DragController.anchorOffset or Vector2.new(0, 0)
        local nextPosition = UDim2.fromOffset(
            desiredAbsolute.X - DragController.parentOrigin.X + anchorOffset.X,
            desiredAbsolute.Y - DragController.parentOrigin.Y + anchorOffset.Y
        )
        DragController.pendingPosition = nextPosition
    end))
    UI.stepWindowDrag = function()
        local position = DragController.pendingPosition
        DragController.pendingPosition = nil
        if DragController.active and State.dragActive and position
            and UI.main and UI.main.Parent and UI.main.Position ~= position then
            UI.main.Position = position
        end
    end
    UI.trackConnection(Services.UserInputService.InputEnded:Connect(function(endedInput)
        if State.dragActive and endedInput.UserInputType == Enum.UserInputType.MouseButton1 then
            stopDrag()
        end
    end))
    local focusOk, focusConnection = pcall(function()
        return Services.UserInputService.WindowFocusReleased:Connect(function()
            if State.dragActive then stopDrag() end
            if UI.stopObbyOrbit then UI.stopObbyOrbit() end
            if UI.releasePreviewScroll then UI.releasePreviewScroll() end
        end)
    end)
    if focusOk and focusConnection then UI.trackConnection(focusConnection) end
    -- ==================== END TITLEBAR DRAG ====================

    local pill = Instance.new("TextButton")
    pill.Name = "RestoreWindow"
    local restoreSize = Services.UserInputService.TouchEnabled and 44 or 34
    pill.Size = UDim2.fromOffset(restoreSize, restoreSize)
    pill.AnchorPoint = Vector2.new(0.5, 0)
    pill.Position = UDim2.new(0.5, 0, 0, 8)
    pill.ZIndex = 4000
    pill.BackgroundColor3 = State.theme.panel
    pill.BackgroundTransparency = UI.transparencyFor("panel", "Sidebar") or 0
    pill.BorderSizePixel = 0
    pill.Text = ""
    pill.AutoButtonColor = false
    pill.Active = false
    pill.Visible = false
    pill.Parent = UI.screen
    UI.addCorner(pill, restoreSize / 2)
    UI.addStroke(pill, UI.metrics.outerStroke, UI.metrics.outerThickness)
    UI.regTheme(pill, "panel", "Sidebar")
    local pillIcon = Instance.new("ImageLabel")
    pillIcon.Size = UDim2.fromOffset(16, 16)
    pillIcon.Position = UDim2.new(0.5, -8, 0.5, -8)
    pillIcon.BackgroundTransparency = 1
    pillIcon.Image = "rbxassetid://7733960981"
    pillIcon.ImageColor3 = State.theme.accent
    pillIcon.Parent = pill
    UI.minimizePill = pill
    UI.positionRestoreButton()

    local minimizeState = nil
    local restoring = false

    local function createTransitionBlocker()
        if UI.transitionBlocker and UI.transitionBlocker.Parent then
            return UI.transitionBlocker
        end
        local blocker = Instance.new("TextButton")
        blocker.Name = "WindowTransitionBlocker"
        blocker.Size = UDim2.fromScale(1, 1)
        blocker.BackgroundTransparency = 1
        blocker.BorderSizePixel = 0
        blocker.Text = ""
        blocker.AutoButtonColor = false
        blocker.Active = true
        blocker.Modal = true
        blocker.ZIndex = 3000
        blocker.Parent = UI.main
        UI.transitionBlocker = blocker
        return blocker
    end

    local function finishVisualTransition(serial, shade, callback)
        if serial ~= UI.windowAnimationSerial then return end
        UI.windowAnimating = false
        if shade and shade.Parent then shade:Destroy() end
        if UI.animationShade == shade then UI.animationShade = nil end
        if UI.transitionBlocker and UI.transitionBlocker.Parent then UI.transitionBlocker:Destroy() end
        UI.transitionBlocker = nil
        callback()
    end

    UI.trackConnection(closeBtn.Activated:Connect(function()
        if State.closed or UI.windowClosing then return end
        if State.dragActive then stopDrag() end
        UI.finishWindowAnimationForDrag()
        if State.openDropdown and State.openDropdown.close then State.openDropdown.close() end
        if UI.stopObbyOrbit then UI.stopObbyOrbit() end
        UI.windowClosing = true
        -- Stop gameplay immediately, but keep the complete visual tree alive
        -- until its fade ends. shutdown owns every task/connection afterwards.
        State.running = false
        if State.cancelObbyCompletion then State.cancelObbyCompletion("close") end
        createTransitionBlocker()
        local scale = UI.baseScale or 1
        UI.tween(UI.windowScale, 0.22, {Scale = scale * 0.96}, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
        local tween = UI.tween(UI.main, 0.22, {
            Position = offsetPosition(UI.main.Position, UI.main.Size.X.Offset * scale * 0.02,
                UI.main.Size.Y.Offset * scale * 0.02 + 8),
            GroupTransparency = 1,
        }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
        onTweenCompleted(tween, function() UI.shutdown("close", true) end)
    end))

    local function restoreWindow()
        if not UI.minimizing or restoring then return end
        restoring = true
        pill.Active = false
        pill.Visible = false
        local saved = minimizeState
        if saved and UI.main and UI.main.Parent then
            UI.main.Size = saved.size
            UI.main.Position = offsetPosition(saved.position, 0, 5)
            UI.main.BackgroundTransparency = saved.transparency
            UI.windowScale.Scale = (UI.baseScale or 1) * 0.97
            UI.main.GroupTransparency = 1
            UI.windowAnimationSerial = (UI.windowAnimationSerial or 0) + 1
            local serial = UI.windowAnimationSerial
            UI.windowAnimating = true
            createTransitionBlocker()
            local shade = nil
            UI.main.Visible = true
            UI.tween(UI.main, 0.18, { Position = saved.position, GroupTransparency = 0 },
                Enum.EasingStyle.Quint, Enum.EasingDirection.Out)

            local scaleTween = UI.tween(UI.windowScale, 0.18, { Scale = UI.baseScale or 1 },
                Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
            onTweenCompleted(scaleTween, function()
                finishVisualTransition(serial, shade, function()
                    minimizeState = nil
                    UI.minimizing = false
                    restoring = false
                    if UI.viewportFitDirty then
                        UI.viewportFitDirty = false
                        UI.applyViewportFit(false)
                    end
                end)
            end)
        else
            UI.minimizing = false
            restoring = false
        end
    end
    pill.Activated:Connect(function()
        -- A drag that just moved the button is not a click.
        if UI.restorePillDragged then
            UI.restorePillDragged = false
            return
        end
        restoreWindow()
    end)
    UI.enableRestorePillDrag(pill)

    minBtn.Activated:Connect(function()
        if UI.minimizing or UI.windowClosing then return end
        if State.openDropdown and State.openDropdown.close then
            State.openDropdown.close()
        end
        if State.dragActive then stopDrag() end
        if UI.finishWindowAnimationForDrag then UI.finishWindowAnimationForDrag() end
        UI.minimizing = true
        minimizeState = {
            size = UI.main.Size,
            position = UI.main.Position,
            transparency = UI.main.BackgroundTransparency,
        }
        UI.windowAnimating = true
        UI.windowAnimationSerial = (UI.windowAnimationSerial or 0) + 1
        local serial = UI.windowAnimationSerial
        createTransitionBlocker()
        local shade = nil
        if UI.stopObbyOrbit then UI.stopObbyOrbit() end
        UI.tween(UI.main, 0.15, { Position = offsetPosition(minimizeState.position, 0, 5), GroupTransparency = 1 },
            Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

        local scaleTween = UI.tween(UI.windowScale, 0.15, { Scale = (UI.baseScale or 1) * 0.97 },
            Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        onTweenCompleted(scaleTween, function()
            finishVisualTransition(serial, shade, function()
                UI.main.Visible = false
                UI.main.Position = minimizeState.position
                UI.windowScale.Scale = UI.baseScale or 1
                pill.Visible = true
                pill.Active = true
            end)
        end)
    end)

    State.windowFullscreen = false
    maxBtn.Activated:Connect(function()
        if UI.minimizing or UI.windowClosing then return end
        State.windowFullscreen = not State.windowFullscreen
        UI.applyViewportFit(true)
    end)

    UI.createTab("Home", "rbxassetid://7733960981")
    UI.createTab("Auto", "rbxassetid://7733917120")
    UI.createTab("Misc", "rbxassetid://6031302931")
    UI.createTab("Stats", "rbxassetid://6034687957")
    UI.createTab("Settings", "rbxassetid://6031280882")

    UI.createPage("Home")
    UI.createPage("Auto")
    UI.createPage("Misc")
    UI.createPage("Stats")
    UI.createPage("Settings")
    UI.setSidebarCollapsed(false, false)
    UI.applyViewportFit(true)
    UI.switchPage("Home")

    local viewportConnection = nil
    local function applyViewportChange()
        if State.dragActive then
            UI.viewportFitDirty = true
        else
            UI.applyViewportFit(true)
        end
    end
    local function bindViewportCamera()
        if viewportConnection then
            UI.removeTrackedConnection(viewportConnection)
            pcall(function() viewportConnection:Disconnect() end)
            viewportConnection = nil
        end
        local camera = Services.Workspace.CurrentCamera
        if camera then
            viewportConnection = UI.trackConnection(
                camera:GetPropertyChangedSignal("ViewportSize"):Connect(applyViewportChange))
        end
    end
    bindViewportCamera()
    UI.trackConnection(Services.Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
        bindViewportCamera()
        applyViewportChange()
    end))
end

function UI.infoRow(parent, key, value)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, 16)
    row.BackgroundTransparency = 1
    row.Parent = parent

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 78, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = key
    label.Font = State.uiFont
    label.TextSize = 10
    label.TextColor3 = State.theme.textSub
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = row
    UI.regTheme(label, "sub")
    UI.regFont(label, 10)

    local val = Instance.new("TextLabel")
    val.Size = UDim2.new(1, -78, 1, 0)
    val.Position = UDim2.new(0, 78, 0, 0)
    val.BackgroundTransparency = 1
    val.Text = tostring(value)
    val.Font = Enum.Font.GothamBold
    val.TextSize = 10
    val.TextColor3 = State.theme.text
    val.TextXAlignment = Enum.TextXAlignment.Left
    val.TextTruncate = Enum.TextTruncate.AtEnd
    val.Parent = row
    UI.regTheme(val, "text")
    UI.regFont(val, 10, true)
    return val
end

-- Whole numbers as plain digits, like the v0.1.2 Stats page.
function UI.formatNumber(value)
    local n = tonumber(value)
    if not n then return value ~= nil and tostring(value) or "N/A" end
    return tostring(math.floor(n + 0.5))
end

-- Count-up for live numbers (Spent rows): a rising value rolls up over 0.4 s
-- on the visible Stats page; anything else (page hidden, value going down,
-- window being dragged) is written at once. One RenderStepped step drives
-- all active counters and does nothing when none is running.
UI.numberAnims = setmetatable({}, { __mode = "k" })
UI.numberShown = setmetatable({}, { __mode = "k" })
function UI.animateNumber(label, target)
    if not label then return end
    target = math.floor(tonumber(target) or 0)
    local from = UI.numberShown[label]
    local anim = UI.numberAnims[label]
    if anim then from = anim.value end
    local visible = State.activePage == "Stats" and UI.main and UI.main.Visible
    if from == nil or not visible or target <= from or State.dragActive then
        UI.numberAnims[label] = nil
        UI.numberShown[label] = target
        UI.setVisualProperty(label, "Text", UI.formatNumber(target))
        return
    end
    UI.numberAnims[label] = { from = from, to = target, value = from, startedAt = tick(), duration = 0.4 }
end

function UI.stepNumberAnims()
    if next(UI.numberAnims) == nil or State.dragActive then return end
    local now = tick()
    for label, anim in pairs(UI.numberAnims) do
        if not label.Parent then
            UI.numberAnims[label] = nil
        else
            local p = math.clamp((now - anim.startedAt) / anim.duration, 0, 1)
            local eased = 1 - (1 - p) ^ 3
            local value = math.floor(anim.from + (anim.to - anim.from) * eased + 0.5)
            if value ~= anim.value or p >= 1 then
                anim.value = value
                label.Text = UI.formatNumber(value)
            end
            if p >= 1 then
                UI.numberShown[label] = anim.to
                UI.numberAnims[label] = nil
            end
        end
    end
end

function UI.statCard(parent, key, title)
    local card = UI.rowBase(parent, "Content", 34)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.55, 0, 1, 0)
    label.Position = UDim2.new(0, 12, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = title
    label.Font = State.uiFont
    label.TextSize = 11
    label.TextColor3 = State.theme.statLabel
    label.TextTransparency = 0
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = card
    UI.regTheme(label, "statLabel")
    UI.regFont(label, 11)

    local val = Instance.new("TextLabel")
    val.Size = UDim2.new(0.45, -24, 1, 0)
    val.Position = UDim2.new(0.55, 12, 0, 0)
    val.BackgroundTransparency = 1
    val.Text = "-"
    val.Font = Enum.Font.GothamBold
    val.TextSize = 12
    val.TextColor3 = State.theme.statValue
    val.TextTransparency = 0
    val.TextXAlignment = Enum.TextXAlignment.Right
    val.TextTruncate = Enum.TextTruncate.AtEnd
    val.Parent = card
    UI.regTheme(val, "statValue")
    UI.regFont(val, 12, true)
    UI.stats[key] = val
end

-- ========================= PROFILE AVATAR PREVIEW =========================
-- The Home profile card shows the live character as a small 3D figure: a
-- sanitised clone (no scripts, sounds, effects, tools or name tags) with every
-- limb put back in its rest pose from the joints and anchored, so a walk or a
-- jump in progress never freezes into the picture. It is rebuilt only while
-- Home is on screen, after a respawn or an appearance change: no render loop,
-- no automatic spin. Dragging the figure turns it. Without a character the
-- card shows the full-body render from the thumbnail service instead.
UI.PROFILE_CARD_H = 120
UI.AVATAR_YAW = math.rad(-18)
UI.AVATAR_PITCH = math.rad(-4)
-- Light travels from the camera's upper right; it turns with the camera, so
-- the side being looked at is always the lit one.
UI.AVATAR_LIGHT = Vector3.new(-0.35, -0.65, -1)

function UI.buildAvatarClone(character, world)
    if not (world and world.Parent) then return nil end
    for _, child in ipairs(world:GetChildren()) do child:Destroy() end
    if not (character and character.Parent) then return nil end

    local wasArchivable = character.Archivable
    local cloneOk, model = pcall(function()
        character.Archivable = true
        return character:Clone()
    end)
    pcall(function() character.Archivable = wasArchivable end)
    if not cloneOk or not model then return nil end

    for _, descendant in ipairs(model:GetDescendants()) do
        if descendant:IsA("LuaSourceContainer")
            or descendant:IsA("Tool")
            or descendant:IsA("Sound")
            or descendant:IsA("ParticleEmitter")
            or descendant:IsA("Fire")
            or descendant:IsA("Smoke")
            or descendant:IsA("Sparkles")
            or descendant:IsA("Trail")
            or descendant:IsA("Beam")
            or descendant:IsA("Light")
            or descendant:IsA("LayerCollector")
            or descendant:IsA("GuiBase3d")
            or descendant:IsA("Highlight")
            or descendant:IsA("ForceField")
            or descendant:IsA("ProximityPrompt")
            or descendant:IsA("ClickDetector")
            or descendant:IsA("Constraint")
            or descendant:IsA("BodyMover") then
            descendant:Destroy()
        end
    end

    local parts, joints, welds, original = {}, {}, {}, {}
    for _, descendant in ipairs(model:GetDescendants()) do
        if descendant:IsA("BasePart") then
            parts[#parts + 1] = descendant
            original[descendant] = descendant.CFrame
        elseif descendant:IsA("JointInstance") then
            joints[#joints + 1] = descendant
        elseif descendant:IsA("WeldConstraint") then
            welds[#welds + 1] = descendant
        end
    end
    if #parts == 0 then
        model:Destroy()
        return nil
    end

    -- Rest pose: walk the joints out from the root with no animation applied.
    -- Only joints between two parts of the clone count, so nothing outside it
    -- is ever moved; parts no joint reaches keep their place in the character.
    local root = model:FindFirstChild("HumanoidRootPart")
    if not (root and root:IsA("BasePart")) then root = model.PrimaryPart end
    local placed = {}
    if root and original[root] then
        placed[root] = original[root]
        local grew = true
        while grew do
            grew = false
            for _, joint in ipairs(joints) do
                local p0, p1 = joint.Part0, joint.Part1
                if p0 and p1 and original[p0] and original[p1]
                    and (placed[p0] == nil) ~= (placed[p1] == nil) then
                    if placed[p0] then
                        placed[p1] = placed[p0] * joint.C0 * joint.C1:Inverse()
                    else
                        placed[p0] = placed[p1] * joint.C1 * joint.C0:Inverse()
                    end
                    grew = true
                end
            end
            for _, weld in ipairs(welds) do
                local p0, p1 = weld.Part0, weld.Part1
                if p0 and p1 and original[p0] and original[p1]
                    and (placed[p0] == nil) ~= (placed[p1] == nil) then
                    if placed[p0] then
                        placed[p1] = placed[p0] * original[p0]:ToObjectSpace(original[p1])
                    else
                        placed[p0] = placed[p1] * original[p1]:ToObjectSpace(original[p0])
                    end
                    grew = true
                end
            end
        end
    end
    for _, joint in ipairs(joints) do joint:Destroy() end
    for _, weld in ipairs(welds) do weld:Destroy() end
    for _, part in ipairs(parts) do
        part.Anchored = true
        part.CanCollide = false
        part.CanTouch = false
        part.CanQuery = false
        if placed[part] then part.CFrame = placed[part] end
    end

    local humanoid = model:FindFirstChildOfClass("Humanoid")
    if humanoid then
        pcall(function()
            humanoid.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
            humanoid.HealthDisplayType = Enum.HumanoidHealthDisplayType.AlwaysOff
        end)
    end

    -- Root at the origin, facing the camera side (+Z).
    model.Name = "AvatarPreview"
    pcall(function() model:PivotTo(CFrame.Angles(0, math.pi, 0)) end)
    model.Parent = world

    -- Frame the visible figure only: an invisible root or hitbox must not
    -- shrink the avatar inside the card.
    local low, high
    for _, part in ipairs(parts) do
        if part.Parent and part.Transparency < 0.98 then
            local cf, half = part.CFrame, part.Size * 0.5
            for x = -1, 1, 2 do for y = -1, 1, 2 do for z = -1, 1, 2 do
                local point = cf * Vector3.new(half.X * x, half.Y * y, half.Z * z)
                low = low and low:Min(point) or point
                high = high and high:Max(point) or point
            end end end
        end
    end
    if not (low and high) then
        local boxOk, boxCF, boxSize = pcall(function() return model:GetBoundingBox() end)
        if not boxOk or not boxCF or not boxSize then
            model:Destroy()
            return nil
        end
        low, high = boxCF.Position - boxSize * 0.5, boxCF.Position + boxSize * 0.5
    end
    local size = high - low
    if size.Magnitude <= 0 then
        model:Destroy()
        return nil
    end
    return model, size, (low + high) * 0.5
end

function UI.applyAvatarCamera()
    local preview = UI.avatarPreview
    if not (preview and preview.size and preview.camera and preview.camera.Parent) then return end
    local size = preview.size
    -- Fitting the figure's diagonal footprint keeps the framing the same at
    -- every angle: the figure never grows, shrinks or clips while it turns.
    local reach = math.sqrt(size.X * size.X + size.Z * size.Z)
    local distance = UI.obbyCameraDistance(preview.camera, Vector3.new(reach, size.Y, reach),
        preview.viewport, 1.03, UI.AVATAR_PITCH, 0)
    local yaw = preview.yaw or UI.AVATAR_YAW
    UI.applyObbyCamera(preview.camera, distance, yaw, UI.AVATAR_PITCH, preview.focus)
    preview.viewport.LightDirection = CFrame.fromEulerAnglesYXZ(0, yaw, 0)
        :VectorToWorldSpace(UI.AVATAR_LIGHT)
end

function UI.refreshAvatarPreview(force)
    local preview = UI.avatarPreview
    if State.closed or not (preview and preview.frame and preview.frame.Parent) then return end
    if force == true then preview.stale = true end
    if not preview.stale or State.dragActive then return end
    local page = UI.pages and UI.pages.Home
    if not (page and page.Visible) then return end
    preview.stale = false
    UI.endAvatarTurn()
    local model, size, focus = UI.buildAvatarClone(player and player.Character, preview.world)
    preview.model, preview.size, preview.focus = model, size, focus
    preview.yaw = UI.AVATAR_YAW
    preview.viewport.Visible = model ~= nil
    preview.still.Visible = model == nil
    if model then UI.applyAvatarCamera() end
end

function UI.beginAvatarTurn(input)
    local preview = UI.avatarPreview
    if State.dragActive or not (preview and preview.model and preview.model.Parent) then return end
    UI.endAvatarTurn()
    local touch = input.UserInputType == Enum.UserInputType.Touch
    local lastX = input.Position.X
    preview.turnMove = UI.trackConnection(Services.UserInputService.InputChanged:Connect(function(changed)
        if touch then
            if changed ~= input then return end
        elseif changed.UserInputType ~= Enum.UserInputType.MouseMovement then
            return
        end
        local x = changed.Position.X
        local scale = math.max(0.001, UI.windowScale and UI.windowScale.Scale or 1)
        -- Drag the figure, not the camera: dragging right turns its front right.
        preview.yaw = (preview.yaw or UI.AVATAR_YAW) - (x - lastX) * 0.012 / scale
        lastX = x
        UI.applyAvatarCamera()
    end))
    preview.turnEnd = UI.trackConnection(Services.UserInputService.InputEnded:Connect(function(ended)
        if ended == input or (not touch and ended.UserInputType == Enum.UserInputType.MouseButton1) then
            UI.endAvatarTurn()
        end
    end))
end

function UI.endAvatarTurn()
    local preview = UI.avatarPreview
    if not preview then return end
    for _, field in ipairs({ "turnMove", "turnEnd" }) do
        local connection = preview[field]
        preview[field] = nil
        if connection then
            UI.removeTrackedConnection(connection)
            pcall(function() connection:Disconnect() end)
        end
    end
end

function UI.buildHome()
    local page = UI.pages.Home
    UI.sectionTitle(page, "PROFILE")

    -- Avatar preview on the left, identity and details on the right.
    local card = UI.rowBase(page, "Content", UI.PROFILE_CARD_H)
    card.Name = "ProfileCard"

    local frame = Instance.new("TextButton")
    frame.Name = "AvatarPreview"
    frame.Size = UDim2.new(0, 92, 1, -16)
    frame.Position = UDim2.new(0, 8, 0, 8)
    frame.BackgroundColor3 = State.theme.panelHover
    frame.BackgroundTransparency = 0.35
    frame.BorderSizePixel = 0
    frame.Text = ""
    frame.AutoButtonColor = false
    frame.Parent = card
    UI.addCorner(frame, UI.metrics.panelRadius)
    UI.regTheme(frame, "hover", "Content")

    local still = Instance.new("ImageLabel")
    still.Name = "AvatarRender"
    still.Size = UDim2.new(1, -8, 1, -8)
    still.Position = UDim2.new(0, 4, 0, 4)
    still.BackgroundTransparency = 1
    still.ScaleType = Enum.ScaleType.Fit
    still.Parent = frame
    if player then
        still.Image = string.format(
            "rbxthumb://type=Avatar&id=%d&w=352&h=352", player.UserId)
    end

    local viewport = Instance.new("ViewportFrame")
    viewport.Name = "AvatarViewport"
    viewport.Size = UDim2.new(1, -8, 1, -8)
    viewport.Position = UDim2.new(0, 4, 0, 4)
    viewport.BackgroundTransparency = 1
    viewport.BorderSizePixel = 0
    viewport.Ambient = Color3.fromRGB(170, 170, 170)
    viewport.LightColor = Color3.fromRGB(200, 200, 200)
    viewport.LightDirection = UI.AVATAR_LIGHT
    viewport.Active = false
    viewport.Visible = false
    viewport.Parent = frame
    local world = Instance.new("WorldModel")
    world.Name = "Avatar"
    world.Parent = viewport
    local camera = Instance.new("Camera")
    camera.Name = "AvatarCamera"
    camera.FieldOfView = 20
    camera.Parent = viewport
    viewport.CurrentCamera = camera
    UI.avatarPreview = {
        frame = frame, viewport = viewport, world = world, camera = camera,
        still = still, yaw = UI.AVATAR_YAW, stale = true,
    }

    local info = Instance.new("Frame")
    info.Name = "Identity"
    info.Size = UDim2.new(1, -124, 1, -16)
    info.Position = UDim2.new(0, 112, 0, 8)
    info.BackgroundTransparency = 1
    info.Parent = card
    local il = Instance.new("UIListLayout")
    il.SortOrder = Enum.SortOrder.LayoutOrder
    il.VerticalAlignment = Enum.VerticalAlignment.Center
    il.Padding = UDim.new(0, 2)
    il.Parent = info

    local displayName = Instance.new("TextLabel")
    displayName.Name = "DisplayName"
    displayName.Size = UDim2.new(1, 0, 0, 20)
    displayName.BackgroundTransparency = 1
    displayName.Text = player and player.DisplayName or "Unknown"
    displayName.Font = State.uiFontStrong or State.uiFont
    displayName.TextSize = State.uiFontSize + 3
    displayName.TextColor3 = State.theme.text
    displayName.TextXAlignment = Enum.TextXAlignment.Left
    displayName.TextTruncate = Enum.TextTruncate.AtEnd
    displayName.LayoutOrder = 1
    displayName.Parent = info
    UI.regTheme(displayName, "text")
    UI.regFont(displayName, State.uiFontSize + 3, true)

    local userName = Instance.new("TextLabel")
    userName.Name = "UserName"
    userName.Size = UDim2.new(1, 0, 0, 14)
    userName.BackgroundTransparency = 1
    userName.Text = player and ("@" .. player.Name) or "Unknown"
    userName.Font = State.uiFont
    userName.TextSize = 10
    userName.TextColor3 = State.theme.textSub
    userName.TextXAlignment = Enum.TextXAlignment.Left
    userName.TextTruncate = Enum.TextTruncate.AtEnd
    userName.LayoutOrder = 2
    userName.Parent = info
    UI.regTheme(userName, "sub")
    UI.regFont(userName, 10)

    local divider = Instance.new("Frame")
    divider.Size = UDim2.new(1, 0, 0, 13)
    divider.BackgroundTransparency = 1
    divider.LayoutOrder = 3
    divider.Parent = info
    local line = Instance.new("Frame")
    line.Size = UDim2.new(1, 0, 0, 1)
    line.Position = UDim2.new(0, 0, 0.5, 0)
    line.BackgroundColor3 = State.theme.border
    line.BackgroundTransparency = UI.metrics.separatorStroke
    line.BorderSizePixel = 0
    line.Parent = divider
    UI.regTheme(line, "line")

    local exec = "Unknown"
    pcall(function()
        if identifyexecutor then
            exec = identifyexecutor()
        elseif getexecutorname then
            exec = getexecutorname()
        end
    end)
    UI.infoRow(info, "Age", player and (player.AccountAge .. " days") or "-").Parent.LayoutOrder = 4
    UI.infoRow(info, "Exec", exec).Parent.LayoutOrder = 5

    -- The 3D figure is built the first time Home is shown, then again only
    -- after a respawn or once the character's appearance has loaded.
    UI.trackConnection(page:GetPropertyChangedSignal("Visible"):Connect(function()
        if page.Visible then task.defer(UI.refreshAvatarPreview) end
    end))
    UI.trackConnection(viewport:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()
        if not State.dragActive then UI.applyAvatarCamera() end
    end))
    frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            UI.beginAvatarTurn(input)
        end
    end)
    if player then
        UI.trackConnection(player.CharacterAdded:Connect(function()
            UI.avatarPreview.stale = true
            task.delay(1, UI.refreshAvatarPreview)
        end))
        UI.trackConnection(player.CharacterAppearanceLoaded:Connect(function()
            task.delay(0.2, UI.refreshAvatarPreview, true)
        end))
    end

    UI.separator(page)
    UI.sectionTitle(page, "GAME")
    local g = UI.rowBase(page, "Content", 72)
    local gthumb = Instance.new("ImageLabel")
    gthumb.Size = UDim2.new(0, 50, 0, 50)
    gthumb.Position = UDim2.new(0, 12, 0.5, -25)
    gthumb.BackgroundColor3 = State.theme.panelHover
    gthumb.BorderSizePixel = 0
    gthumb.ScaleType = Enum.ScaleType.Crop
    gthumb.Parent = g
    UI.addCorner(gthumb, 7)
    UI.regTheme(gthumb, "hover", "Content")
    local gi = Instance.new("Frame")
    gi.Size = UDim2.new(1, -78, 1, -16)
    gi.Position = UDim2.new(0, 72, 0, 8)
    gi.BackgroundTransparency = 1
    gi.Parent = g
    local gil = Instance.new("UIListLayout")
    gil.Padding = UDim.new(0, 2)
    gil.Parent = gi
    local gName = UI.infoRow(gi, "Name", "Loading...")
    local gBy = UI.infoRow(gi, "By", "...")
    UI.infoRow(gi, "Project", SCRIPT_NAME)
    State.startHomeMetadata = function()
        if State.homeMetadataStarted or State.closed then return end
        State.homeMetadataStarted = true
        UI.resolveInfoCreator(function()
            if State.closed then return end
            local product = UI.infoCreatorCache and UI.infoCreatorCache.productInfo
            if type(product) == "table" then
                UI.setVisualProperty(gName, "Text", product.Name or "Unknown")
                UI.setVisualProperty(gBy, "Text", product.Creator and product.Creator.Name or "Unknown")
                if product.IconImageAssetId then
                    UI.setVisualProperty(gthumb, "Image",
                        "rbxassetid://" .. tostring(product.IconImageAssetId))
                end
            else
                UI.setVisualProperty(gName, "Text", "Unknown")
                UI.setVisualProperty(gBy, "Text", "Unknown")
            end
        end)
    end

    UI.separator(page)
    UI.sectionTitle(page, "SERVER")
    local s = UI.rowBase(page, "Content", 62)
    UI.addPadding(s, 6, 12, 6, 12)
    local sl = Instance.new("UIListLayout")
    sl.Padding = UDim.new(0, 1)
    sl.Parent = s
    UI.serverPlayers = UI.infoRow(s, "Players", #Services.Players:GetPlayers() .. " / " .. Services.Players.MaxPlayers)
    UI.serverTime = UI.infoRow(s, "Time", "0s")
    UI.serverPing = UI.infoRow(s, "Ping", "...")

    UI.log("UI loaded - " .. SCRIPT_VERSION, "UI")
end

local updateAntiAfk
local processObby
local processBuild
local safeCall
local eventItemLookup
local processEventGrid
local processSpinReward
local startLoops

local bootstrapQueue = {}
local bootstrapHead, bootstrapTail = 1, 0
local bootstrapBusy, bootstrapPump = false, nil

local function runIsCurrent()
    return State.running and not State.closed
        and (not _G or _G.MergeShopRunId == RUN_ID)
end

local function enqueueBootstrap(name, initializer)
    if not runIsCurrent() or type(initializer) ~= "function" then return false end
    bootstrapTail = bootstrapTail + 1
    bootstrapQueue[bootstrapTail] = { name = tostring(name or bootstrapTail), fn = initializer }
    return true
end

local function enqueueBootstrapWorker(name, worker)
    return enqueueBootstrap(name, function()
        if not runIsCurrent() then return end
        task.spawn(function()
            if runIsCurrent() then worker() end
        end)
    end)
end

local function ensureBootstrapPump()
    if bootstrapPump then return end
    bootstrapPump = UI.trackConnection(Services.RunService.Heartbeat:Connect(function()
        if runIsCurrent() then
            Perf.frameId = (Perf.frameId or 0) + 1
        else
            for index = bootstrapHead, bootstrapTail do bootstrapQueue[index] = nil end
            bootstrapHead = bootstrapTail + 1
            return
        end
        if bootstrapBusy then return end
        local item = bootstrapQueue[bootstrapHead]
        if not item then return end
        bootstrapQueue[bootstrapHead] = nil
        bootstrapHead = bootstrapHead + 1
        bootstrapBusy = true
        local started = os.clock()
        State.ownedTasks[coroutine.running()] = "bootstrap"
        local ok, err = xpcall(item.fn, debug.traceback)
        State.ownedTasks[coroutine.running()] = nil
        State.bootstrapDurations = State.bootstrapDurations or {}
        State.bootstrapDurations[item.name] = os.clock() - started
        bootstrapBusy = false
        if not ok and runIsCurrent() then
            UI.log("[Bootstrap:" .. item.name .. "] " .. tostring(err), "Bootstrap", "ERROR")
        end
    end))
end

local INFO_SIZE_MODES = {
    Small = Vector2.new(450, 292),
    Medium = Vector2.new(500, 330),
    Large = Vector2.new(540, 356),
    ["Extra Large"] = Vector2.new(566, 360),
}

UI.infoCreatorCache = UI.infoCreatorCache or {
    loading = false,
    resolved = false,
    waiters = {},
    warned = false,
}

function UI.resolveInfoCreator(callback)
    local cache = UI.infoCreatorCache
    if cache.resolved then
        if callback then
            local scheduledRunId = RUN_ID
            task.defer(function()
                if State.closed or (_G and _G.MergeShopRunId ~= scheduledRunId) then return end
                pcall(callback, cache.result)
            end)
        end
        return
    end
    if callback then cache.waiters[#cache.waiters + 1] = callback end
    if cache.loading then return end
    cache.loading = true

    local scheduledRunId = RUN_ID
    task.spawn(function()
        local neutralAvatar = "rbxasset://textures/ui/GuiImagePlaceholder.png"
        local result = {
            name = "Unknown",
            id = nil,
            thumbnail = neutralAvatar,
            creatorType = "Unknown",
            groupId = nil,
        }
        local resolvedOk, resolveError = xpcall(function()
            local productInfo = cache.productInfo
            local productOk = type(productInfo) == "table"
            if not productOk then
                productOk, productInfo = pcall(function()
                    return Services.MarketplaceService:GetProductInfo(game.PlaceId)
                end)
            end
            if productOk and type(productInfo) == "table" then
                cache.productInfo = productInfo
                local creator = type(productInfo.Creator) == "table" and productInfo.Creator or {}
                local creatorType = tostring(creator.CreatorType or creator.Type or "User")
                result.creatorType = creatorType
                local targetId = tonumber(creator.CreatorTargetId or creator.Id)
                if creatorType:lower():find("group", 1, true) and targetId then
                    result.groupId = targetId
                    if State.closed or (_G and _G.MergeShopRunId ~= scheduledRunId) then return end
                    local groupOk, groupInfo = pcall(function()
                        return Services.GroupService:GetGroupInfoAsync(targetId)
                    end)
                    if groupOk and type(groupInfo) == "table" then
                        cache.groupInfo = groupInfo
                        local owner = type(groupInfo.Owner) == "table" and groupInfo.Owner or nil
                        local ownerId = owner and tonumber(owner.Id)
                        local ownerName = owner and tostring(owner.Name or "") or ""
                        if ownerId and ownerId > 0 and ownerName ~= "" then
                            cache.owner = owner
                            result.name = ownerName
                            result.id = ownerId
                        end
                    end
                elseif targetId and targetId > 0 then
                    result.name = tostring(creator.Name or "Unknown")
                    result.id = targetId
                end
            end

            if result.id then
                result.thumbnail = string.format(
                    "rbxthumb://type=AvatarHeadShot&id=%d&w=150&h=150", result.id)
                cache.thumbnail = result.thumbnail
            end
        end, debug.traceback)

        if (not resolvedOk or not result.id) and not cache.warned then
            cache.warned = true
            local detail = not resolvedOk and (": " .. tostring(resolveError)) or ""
            warn("[Merge Shop] Unable to resolve the Roblox account that owns the game creator group" .. detail)
        end

        cache.result = result
        cache.loading = false
        cache.resolved = true
        local waiters = cache.waiters
        cache.waiters = {}
        if State.closed or (_G and _G.MergeShopRunId ~= scheduledRunId) then return end
        for _, waiter in ipairs(waiters) do
            task.defer(function()
                if State.closed or (_G and _G.MergeShopRunId ~= scheduledRunId) then return end
                pcall(waiter, result)
            end)
        end
    end)
end

function UI.applyInfoSize(animated)
    if State.dragActive then
        UI.infoSizeDirty = true
        return
    end
    UI.infoSizeDirty = nil
    local box = UI.infoBox
    if not (box and box.Parent and UI.main) then return end
    local requested = INFO_SIZE_MODES[Settings.infoSizeMode] or INFO_SIZE_MODES.Medium
    local mainSize = Vector2.new(UI.main.Size.X.Offset, UI.main.Size.Y.Offset)
    local fallbackW = UI.main.Size.X.Offset > 0 and UI.main.Size.X.Offset or WIN_W
    local fallbackH = UI.main.Size.Y.Offset > 0 and UI.main.Size.Y.Offset or WIN_H
    local availableW = math.max(1, math.floor((mainSize.X > 0 and mainSize.X or fallbackW)) - 28)
    local availableH = math.max(1, math.floor((mainSize.Y > 0 and mainSize.Y or fallbackH)) - 28)
    local goal = UDim2.fromOffset(math.min(requested.X, availableW), math.min(requested.Y, availableH))
    UI.infoTargetSize = goal
    if not UI.infoAnimating then box.Size = goal end
    return goal
end

function UI.animateInfoOpen()
    UI.setPageScrollLock("info", true)
    local overlay, box = UI.infoOverlay, UI.infoBox
    if not (overlay and overlay.Parent and box and box.Parent) then return end
    UI.infoAnimationSerial = (UI.infoAnimationSerial or 0) + 1
    local serial = UI.infoAnimationSerial
    UI.infoAnimating = true
    local targetSize = UI.infoTargetSize or UI.applyInfoSize(false) or box.Size
    -- Same family as the window: a small inset plus a fade, nothing else. The
    -- panel is already fully populated before this runs.
    box.Size = targetSize
    box.Position = UDim2.new(0.5, 0, 0.5, 8)
    box.GroupTransparency = 1
    overlay.BackgroundTransparency = 1
    overlay.Visible = true
    UI.tween(overlay, 0.16, { BackgroundTransparency = 0.62 },
        Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    local boxTween = UI.tween(box, 0.20, {
        Position = UDim2.fromScale(0.5, 0.5), GroupTransparency = 0,
        BackgroundTransparency = UI.transparencyFor("panel", "Content") or 0,
    }, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
    UI.onTweenCompleted(boxTween, function()
        if serial ~= UI.infoAnimationSerial then return end
        UI.infoAnimating = false
        box.Size = UI.infoTargetSize or targetSize
    end)
end

function UI.animateInfoClose()
    local overlay, box = UI.infoOverlay, UI.infoBox
    if not (overlay and overlay.Parent and box and box.Parent)
        or not overlay.Visible then return end
    if State.openDropdown and State.openDropdown.close then State.openDropdown.close() end
    UI.infoAnimationSerial = (UI.infoAnimationSerial or 0) + 1
    local serial = UI.infoAnimationSerial
    UI.infoAnimating = true
    local targetSize = UI.infoTargetSize or box.Size
    UI.tween(overlay, 0.16, { BackgroundTransparency = 1 },
        Enum.EasingStyle.Quad, Enum.EasingDirection.In)
    local boxTween = UI.tween(box, 0.17, {
        Position = UDim2.new(0.5, 0, 0.5, 8), GroupTransparency = 1,
    }, Enum.EasingStyle.Quart, Enum.EasingDirection.In)
    UI.onTweenCompleted(boxTween, function()
        if serial ~= UI.infoAnimationSerial then return end
        overlay.Visible = false
        UI.setPageScrollLock("info", false)
        overlay.BackgroundTransparency = 0.62
        box.Size = UI.infoTargetSize or targetSize
        box.BackgroundTransparency = UI.transparencyFor("panel", "Content") or 0
        UI.infoAnimating = false
    end)
end

function UI.openInfoWindow()
    if State.dragActive then
        UI.infoOpenPending = true
        return
    end
    if UI.infoOverlay and UI.infoOverlay.Parent then
        if UI.refreshInfoPlayers then UI.refreshInfoPlayers() end
        UI.applyInfoSize(false)
        if not UI.infoOverlay.Visible then UI.animateInfoOpen() end
        return
    end
    UI.infoModalConnections = {}

    local overlay = Instance.new("TextButton")
    overlay.Name = "InfoOverlay"
    overlay.Size = UDim2.new(1, 0, 1, 0)
    overlay.BackgroundColor3 = Color3.new(0, 0, 0)
    overlay.BackgroundTransparency = 0.62
    overlay.BorderSizePixel = 0
    overlay.Text = ""
    overlay.AutoButtonColor = false
    overlay.Active = true
    overlay.Modal = true
    overlay.Visible = false
    overlay.ZIndex = 700
    overlay.Parent = UI.main
    UI.addCorner(overlay, UI.metrics.outerRadius)
    UI.infoOverlay = overlay

    local box = Instance.new("CanvasGroup")
    box.Name = "InfoPanel"
    box.AnchorPoint = Vector2.new(0.5, 0.5)
    box.Position = UDim2.new(0.5, 0, 0.5, 0)
    box.Size = UDim2.fromOffset(1, 1)
    box.BackgroundColor3 = State.theme.panel
    box.BackgroundTransparency = UI.transparencyFor("panel", "Content")
    box.BorderSizePixel = 0
    box.ClipsDescendants = true
    box.Active = true
    box.ZIndex = 701
    box.Parent = overlay
    UI.infoBox = box
    UI.addCorner(box, UI.metrics.outerRadius)
    local infoStroke = UI.addStroke(box, UI.metrics.outerStroke, UI.metrics.outerThickness)
    infoStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.regTheme(box, "panel", "Content")

    local title = Instance.new("TextLabel")
    title.Name = "Title"
    title.Size = UDim2.new(1, -52, 0, 34)
    title.Position = UDim2.fromOffset(14, 0)
    title.BackgroundTransparency = 1
    title.Text = "Info"
    title.Font = Enum.Font.GothamBold
    title.TextSize = 12
    title.TextColor3 = State.theme.text
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.ZIndex = 702
    title.Parent = box
    UI.regTheme(title, "text")
    UI.regFont(title, 12, true)

    local close = Instance.new("TextButton")
    close.Name = "Close"
    close.Size = UDim2.fromOffset(28, 28)
    close.Position = UDim2.new(1, -34, 0, 3)
    close.BackgroundTransparency = 1
    close.BorderSizePixel = 0
    close.Text = ""
    close.AutoButtonColor = false
    close.ZIndex = 703
    close.Parent = box
    UI.addCorner(close, 6)

    local closeLines = {}
    for _, rotation in ipairs({ 45, -45 }) do
        local line = Instance.new("Frame")
        line.Size = UDim2.fromOffset(12, 2)
        line.AnchorPoint = Vector2.new(0.5, 0.5)
        line.Position = UDim2.new(0.5, 0, 0.5, 0)
        line.Rotation = rotation
        line.BackgroundColor3 = State.theme.textSub
        line.BorderSizePixel = 0
        line.ZIndex = 704
        line.Parent = close
        UI.addCorner(line, 1)
        UI.regTheme(line, "subLine")
        closeLines[#closeLines + 1] = line
    end
    close.MouseEnter:Connect(function()
        if State.dragActive then return end
        for _, line in ipairs(closeLines) do line.BackgroundColor3 = State.theme.text end
    end)
    close.MouseLeave:Connect(function()
        if State.dragActive then return end
        for _, line in ipairs(closeLines) do line.BackgroundColor3 = State.theme.textSub end
    end)

    local body = Instance.new("ScrollingFrame")
    body.Name = "InfoContent"
    body.Size = UDim2.new(1, -24, 1, -50)
    body.Position = UDim2.fromOffset(12, 38)
    body.BackgroundTransparency = 1
    body.BorderSizePixel = 0
    body.Active = true
    body.ScrollingEnabled = true
    body.ScrollingDirection = Enum.ScrollingDirection.Y
    body.ScrollBarThickness = 0
    body.ScrollBarImageTransparency = 1
    body.VerticalScrollBarInset = Enum.ScrollBarInset.None
    body.ElasticBehavior = Enum.ElasticBehavior.WhenScrollable
    body.CanvasSize = UDim2.fromOffset(0, 0)
    body.ZIndex = 702
    body.Parent = box
    UI.infoScroll = body

    local bodyLayout = Instance.new("UIListLayout")
    bodyLayout.Padding = UDim.new(0, 6)
    bodyLayout.SortOrder = Enum.SortOrder.LayoutOrder
    bodyLayout.Parent = body

    local creatorCard = Instance.new("Frame")
    creatorCard.Name = "GameCreator"
    creatorCard.Size = UDim2.new(1, -2, 0, 84)
    creatorCard.LayoutOrder = 10
    creatorCard.BackgroundColor3 = State.theme.panelInner
    creatorCard.BackgroundTransparency = UI.transparencyFor("row", "Content")
    creatorCard.BorderSizePixel = 0
    creatorCard.ZIndex = 702
    creatorCard.Parent = body
    UI.addCorner(creatorCard, UI.metrics.panelRadius)
    UI.addStroke(creatorCard, UI.metrics.rowStroke, UI.metrics.rowThickness)
    UI.regTheme(creatorCard, "row", "Content")

    local creatorAvatar = Instance.new("ImageLabel")
    creatorAvatar.Name = "CreatorAvatar"
    creatorAvatar.Size = UDim2.fromOffset(58, 58)
    creatorAvatar.Position = UDim2.new(0, 12, 0.5, -29)
    creatorAvatar.BackgroundColor3 = State.theme.panelHover
    creatorAvatar.BackgroundTransparency = UI.transparencyFor("button", "Content")
    creatorAvatar.BorderSizePixel = 0
    creatorAvatar.ScaleType = Enum.ScaleType.Crop
    creatorAvatar.Image = "rbxasset://textures/ui/GuiImagePlaceholder.png"
    creatorAvatar.ZIndex = 703
    creatorAvatar.Parent = creatorCard
    UI.addCorner(creatorAvatar, 29)
    UI.regTheme(creatorAvatar, "button", "Content")

    local creatorInfo = Instance.new("Frame")
    creatorInfo.Name = "CreatorDetails"
    creatorInfo.Size = UDim2.new(1, -88, 0, 52)
    creatorInfo.Position = UDim2.new(0, 80, 0.5, -26)
    creatorInfo.BackgroundTransparency = 1
    creatorInfo.ZIndex = 703
    creatorInfo.Parent = creatorCard
    local creatorLayout = Instance.new("UIListLayout")
    creatorLayout.Padding = UDim.new(0, 1)
    creatorLayout.Parent = creatorInfo
    local creatorNameValue = UI.infoRow(creatorInfo, "Creator", "Loading...")
    local creatorIdValue = UI.infoRow(creatorInfo, "Creator ID", "...")
    UI.infoRow(creatorInfo, "Game", "Merge Shop")
    for _, row in ipairs(creatorInfo:GetChildren()) do
        if row:IsA("Frame") then
            row.ZIndex = 703
            for _, label in ipairs(row:GetChildren()) do
                if label:IsA("GuiObject") then label.ZIndex = 704 end
            end
        end
    end

    UI.resolveInfoCreator(function(result)
        if UI.infoOverlay ~= overlay or not overlay.Parent or not creatorCard.Parent then return end
        UI.setVisualProperty(creatorNameValue, "Text", result.name or "Unknown")
        UI.setVisualProperty(creatorIdValue, "Text", result.id and tostring(result.id) or "N/A")
        UI.setVisualProperty(creatorAvatar, "Image", result.thumbnail or "")
    end)

    local playersTitle = Instance.new("TextLabel")
    playersTitle.Name = "PlayersTitle"
    playersTitle.Size = UDim2.new(1, -2, 0, 16)
    playersTitle.LayoutOrder = 20
    playersTitle.BackgroundTransparency = 1
    playersTitle.Text = "PLAYERS IN SERVER"
    playersTitle.Font = Enum.Font.GothamBold
    playersTitle.TextSize = 10
    playersTitle.TextColor3 = State.theme.textSub
    playersTitle.TextXAlignment = Enum.TextXAlignment.Left
    playersTitle.ZIndex = 702
    playersTitle.Parent = body
    UI.regTheme(playersTitle, "sub")
    UI.regFont(playersTitle, 10, true)

    local list = Instance.new("Frame")
    list.Name = "Players"
    list.Size = UDim2.new(1, -2, 0, 0)
    list.LayoutOrder = 30
    list.BackgroundTransparency = 1
    list.BorderSizePixel = 0
    list.ZIndex = 702
    list.Parent = body

    local listLayout = Instance.new("UIListLayout")
    listLayout.Padding = UDim.new(0, 5)
    listLayout.SortOrder = Enum.SortOrder.LayoutOrder
    listLayout.Parent = list

    local function bind(signal, callback)
        local conn = UI.trackConnection(signal:Connect(callback))
        UI.infoModalConnections[#UI.infoModalConnections + 1] = conn
        return conn
    end
    bind(bodyLayout:GetPropertyChangedSignal("AbsoluteContentSize"), function()
        UI.setCanvasSize(body, UDim2.new(0, 0, 0, UI.logicalLength(bodyLayout.AbsoluteContentSize.Y) + 4))
    end)
    bind(listLayout:GetPropertyChangedSignal("AbsoluteContentSize"), function()
        local size = UDim2.new(1, -2, 0, UI.logicalLength(listLayout.AbsoluteContentSize.Y))
        if State.dragActive then
            UI.setVisualProperty(list, "Size", size)
        elseif list.Parent and list.Size ~= size then
            list.Size = size
        end
    end)

    local rows = {}
    local function addPlayer(plr)
        if not plr or rows[plr] or not overlay.Parent then return end
        local card = Instance.new("Frame")
        card.Name = "Player_" .. tostring(plr.UserId)
        card.Size = UDim2.new(1, -2, 0, 46)
        card.BackgroundColor3 = State.theme.panelInner
        card.BackgroundTransparency = UI.transparencyFor("row", "Content")
        card.BorderSizePixel = 0
        card.ZIndex = 703
        card.Parent = list
        UI.addCorner(card, UI.metrics.panelRadius)
        UI.addStroke(card, UI.metrics.rowStroke, UI.metrics.rowThickness)
        UI.regTheme(card, "row", "Content")
        rows[plr] = card

        local avatar = Instance.new("ImageLabel")
        avatar.Name = "Avatar"
        avatar.Size = UDim2.fromOffset(32, 32)
        avatar.Position = UDim2.new(0, 8, 0.5, -16)
        avatar.BackgroundColor3 = State.theme.panelHover
        avatar.BackgroundTransparency = UI.transparencyFor("button", "Content")
        avatar.BorderSizePixel = 0
        avatar.ScaleType = Enum.ScaleType.Crop
        avatar.ZIndex = 704
        avatar.Parent = card
        UI.addCorner(avatar, 16)
        UI.regTheme(avatar, "button", "Content")

        local username = Instance.new("TextLabel")
        username.Name = "Username"
        username.Size = UDim2.new(1, -56, 0, 18)
        username.Position = UDim2.fromOffset(50, 5)
        username.BackgroundTransparency = 1
        username.Text = "@" .. plr.Name
        username.Font = Enum.Font.GothamBold
        username.TextSize = 11
        username.TextColor3 = State.theme.text
        username.TextXAlignment = Enum.TextXAlignment.Left
        username.TextTruncate = Enum.TextTruncate.AtEnd
        username.ZIndex = 704
        username.Parent = card
        UI.regTheme(username, "text")
        UI.regFont(username, 11, true)

        local age = Instance.new("TextLabel")
        age.Name = "AccountAge"
        age.Size = UDim2.new(1, -56, 0, 15)
        age.Position = UDim2.fromOffset(50, 24)
        age.BackgroundTransparency = 1
        age.Text = "Account age: " .. tostring(plr.AccountAge) .. " days"
        age.Font = State.uiFont
        age.TextSize = 9
        age.TextColor3 = State.theme.textSub
        age.TextXAlignment = Enum.TextXAlignment.Left
        age.TextTruncate = Enum.TextTruncate.AtEnd
        age.ZIndex = 704
        age.Parent = card
        UI.regTheme(age, "sub")
        UI.regFont(age, 9)

        avatar.Image = string.format(
            "rbxthumb://type=AvatarHeadShot&id=%d&w=100&h=100", plr.UserId)
    end

    local function removePlayer(plr)
        local card = rows[plr]
        rows[plr] = nil
        if card then card:Destroy() end
    end
    local function refreshPlayers()
        if State.dragActive then
            State.infoPlayersDirty = true
            return
        end
        State.infoPlayersDirty = false
        local present = {}
        for _, plr in ipairs(Services.Players:GetPlayers()) do
            present[plr] = true
            addPlayer(plr)
        end
        for plr in pairs(rows) do
            if not present[plr] then removePlayer(plr) end
        end
    end
    UI.refreshInfoPlayers = refreshPlayers
    refreshPlayers()
    bind(Services.Players.PlayerAdded, refreshPlayers)
    bind(Services.Players.PlayerRemoving, refreshPlayers)

    bind(UI.main:GetPropertyChangedSignal("AbsoluteSize"), function()
        if overlay.Parent and overlay.Visible then UI.applyInfoSize(false) end
    end)

    local function closeModal()
        if overlay and overlay.Parent then UI.animateInfoClose() end
    end

    close.Activated:Connect(closeModal)
    UI.applyInfoSize(false)
    UI.animateInfoOpen()
end
local buyFreeVendorOffers

-- Auto-buy-Free-Items status: short label + dot color, driven ONLY by
-- Settings.vendorAutoFree and the latest free-offer scan result (never the manual
-- Start/Stop buyer). states: off / scanning / none / free / bought / failed.
setVendorAutoFreeStatus = function(state)
    local theme = State.theme or {}
    local dim = theme.textSub
    local map = {
        off = { "Off", dim },
        scanning = { "Scanning", theme.tlYellow or theme.accent },
        none = { "No free items", theme.tlYellow or theme.accent },
        free = { "Free item", theme.tlGreen or theme.accent },
        bought = { "Bought", theme.tlGreen or theme.accent },
        failed = { "Failed", theme.tlRed or dim },
    }
    local entry = map[state] or map.off
    if UI.vendorStatus then
        UI.setVisualProperty(UI.vendorStatus, "Text", entry[1])
    end
    if UI.vendorStatusDot and entry[2] then
        UI.setVisualProperty(UI.vendorStatusDot, "BackgroundColor3", entry[2])
    end
end

-- ========================= OBBY COURSE PREVIEW =========================
-- One ViewportFrame owns the small card and one owns the zoom modal. Both are
-- fed by the same sanitised clone routine: never four viewports at once, never
-- a RenderStepped, never an automatic spin.

UI.OBBY_PREVIEW_H = 132

-- Clone a course out of ReplicatedStorage.Obbies, strip everything that could
-- run or collide, and re-center it on the WorldModel origin. Returns the model
-- plus its real bounding size, or nil when the difficulty cannot be shown.
function UI.buildObbyCourseClone(difficulty, world)
    if not (world and world.Parent) then return nil end
    for _, child in ipairs(world:GetChildren()) do child:Destroy() end

    local obbies = Services.ReplicatedStorage:FindFirstChild("Obbies")
    local source = obbies and obbies:FindFirstChild(difficulty)
    if not (source and source:IsA("Model")) then return nil end

    local cloneOk, course = pcall(function() return source:Clone() end)
    if not cloneOk or not course then return nil end

    local partCount = 0
    for _, descendant in ipairs(course:GetDescendants()) do
        if descendant:IsA("LuaSourceContainer")
            or descendant:IsA("ParticleEmitter")
            or descendant:IsA("Sound")
            or descendant:IsA("Fire")
            or descendant:IsA("Smoke")
            or descendant:IsA("Sparkles") then
            descendant:Destroy()
        elseif descendant:IsA("BasePart") then
            descendant.Anchored = true
            descendant.CanCollide = false
            descendant.CanTouch = false
            descendant.CanQuery = false
            partCount = partCount + 1
        end
    end
    if partCount == 0 then
        course:Destroy()
        return nil
    end

    course.Name = "Preview_" .. tostring(difficulty)
    course.Parent = world
    local boundsOk, boundsCF, boundsSize = pcall(function()
        local cf, size = course:GetBoundingBox()
        return cf, size
    end)
    if not boundsOk or not boundsCF or not boundsSize or boundsSize.Magnitude <= 0 then
        course:Destroy()
        return nil
    end
    pcall(function()
        course:PivotTo(boundsCF:Inverse() * course:GetPivot())
    end)
    local centeredOk, _, centeredSize = pcall(function()
        local cf, size = course:GetBoundingBox()
        return cf, size
    end)
    if not centeredOk or not centeredSize then
        course:Destroy()
        return nil
    end
    return course, centeredSize
end

-- Distance is solved from the projected silhouette of the real bounding box at
-- the current pitch, against the real viewport aspect. A tall Evil tower, a
-- long flat Easy course and a compact Medium one therefore each end up filling
-- the frame instead of sharing one conservative bounding-sphere number.
function UI.obbyCameraDistance(camera, size, viewport, margin, pitch, yaw)
    if not size then return 40 end
    local absolute = viewport and viewport.AbsoluteSize
    local aspect = absolute and absolute.Y > 0 and absolute.X > 0 and absolute.X / absolute.Y or 1
    local tanY = math.max(math.tan(math.rad(camera and camera.FieldOfView or 38) * 0.5), 0.05)
    local tanX = math.max(tanY * aspect, 0.05)
    local rotation = CFrame.fromEulerAnglesYXZ(0, yaw or math.rad(38), 0)
        * CFrame.fromEulerAnglesYXZ(-math.abs(pitch or math.rad(26)), 0, 0)
    local distance = 1
    -- Fit all eight corners, including their depth towards the camera. A
    -- silhouette-only formula clips near corners on long/rotated courses.
    for x = -1, 1, 2 do for y = -1, 1, 2 do for z = -1, 1, 2 do
        local p = rotation:VectorToObjectSpace(Vector3.new(size.X*x/2, size.Y*y/2, size.Z*z/2))
        distance = math.max(distance, p.Z + math.abs(p.X) / tanX, p.Z + math.abs(p.Y) / tanY)
    end end end
    return distance * (margin or 1.06)
end

function UI.applyObbyCamera(camera, distance, yaw, pitch, focus)
    if not camera then return end
    focus = focus or Vector3.new(0, 0, 0)
    local offset = CFrame.fromEulerAnglesYXZ(0, yaw or 0, 0)
        * CFrame.fromEulerAnglesYXZ(pitch or 0, 0, 0)
        * Vector3.new(0, 0, distance)
    camera.CFrame = CFrame.lookAt(focus + offset, focus)
end

-- Countdown source: the Auto Obby controller state only. No second clock, no
-- Remote, no ping. When the controller has no proof at all the label says so
-- instead of inventing a per-difficulty timer.
function UI.obbyCountdownText()
    if not Settings.handleObstacleCourse then return "Auto Obby: Off" end
    local snapshot = State.lastObbySnapshot
    local selected = Settings.obstacleDifficulty
    local difficulty = snapshot and snapshot.selected == selected
        and snapshot.difficulties and snapshot.difficulties[selected]
    if difficulty and difficulty.available == false then
        return "Auto Obby: " .. tostring(selected) .. " locked"
    end
    if State.obbyState == "starting" then return "Auto Obby: Confirming start" end
    if State.obbyState == "running" or State.obbyState == "finishing" then return "Auto Obby: Running" end
    local readyAt = tonumber(State.obbyReadyAt)
    if readyAt == nil then
        local lastStart = tonumber(State.obbyLastStart)
        local cooldown = tonumber(State.obbyCooldown)
        if lastStart and cooldown and cooldown > 0 then
            readyAt = lastStart + cooldown
        end
    end
    if readyAt == nil and State.obbyReadFallbackReadyAt then
        readyAt = tonumber(State.obbyReadFallbackReadyAt())
    end
    if readyAt == nil then return "Auto Obby: Unavailable" end
    -- Recomputed from the timestamp every tick, so a skipped update never
    -- costs a second and a lag spike self-corrects on the next one.
    local remaining = math.floor(readyAt - os.time())
    if remaining <= 0 then return "Auto Obby: Ready" end
    local hours = math.floor(remaining / 3600)
    local minutes = math.floor((remaining % 3600) / 60)
    local seconds = remaining % 60
    if hours > 0 then
        return string.format("Auto Obby: %dh %02dm %02ds", hours, minutes, seconds)
    end
    return string.format("Auto Obby: %dm %02ds", minutes, seconds)
end

function UI.refreshObbyCountdown()
    local label = UI.obbyPreviewSub
    if not (label and label.Parent) then return end
    UI.setVisualProperty(label, "Text", UI.obbyCountdownText())
end

function UI.updateObbyPreview(difficulty)
    difficulty = tostring(difficulty or "Hard")
    if State.dragActive then
        UI.obbyPreviewPending = difficulty
        return false
    end
    UI.obbyPreviewPending = nil

    local row, viewport, world, camera = UI.obbyPreviewRow,
        UI.obbyPreviewViewport, UI.obbyPreviewWorld, UI.obbyPreviewCamera
    if not (row and row.Parent and viewport and world and camera) then return false end

    UI.obbyPreviewDifficulty = difficulty
    if UI.obbyPreviewName and UI.obbyPreviewName.Parent then
        UI.obbyPreviewName.Text = difficulty
    end
    UI.refreshObbyCountdown()
    row.Size = UDim2.new(1, 0, 0, UI.OBBY_PREVIEW_H)
    row.Visible = true
    local fallback = UI.obbyPreviewFallback

    UI.obbyPreviewModel = nil
    local course, size = UI.buildObbyCourseClone(difficulty, world)
    if not course then
        -- Never leave an empty ViewportFrame behind.
        viewport.Visible = false
        if fallback and fallback.Parent then fallback.Visible = true end
        UI.obbyPreviewSize = nil
        return false
    end

    viewport.Visible = true
    if fallback and fallback.Parent then fallback.Visible = false end
    camera.FieldOfView = 38
    UI.applyObbyCamera(camera,
        UI.obbyCameraDistance(camera, size, viewport, 1.06, math.rad(26)),
        math.rad(38), math.rad(-26))
    viewport.CurrentCamera = camera
    UI.obbyPreviewModel = course
    UI.obbyPreviewSize = size
    if UI.obbyModalOverlay and UI.obbyModalOverlay.Parent
        and UI.obbyModalOverlay.Visible and UI.loadObbyModalCourse then
        UI.loadObbyModalCourse(difficulty)
    end
    return true
end

function UI.createObbyPreview(parent, difficulty)
    -- One light outline on the card itself. Nothing inside it - not the name,
    -- not the countdown, not the viewport - carries a border of its own.
    local row = UI.rowBase(parent, "Content", UI.OBBY_PREVIEW_H)
    row.Name = "ObbyPreview"
    row.Visible = false
    UI.obbyPreviewRow = row

    local frame = Instance.new("TextButton")
    frame.Name = "CoursePreview"
    frame.Size = UDim2.new(0, 180, 1, -16)
    frame.Position = UDim2.new(0, 8, 0, 8)
    frame.BackgroundColor3 = State.theme.panelHover
    frame.BackgroundTransparency = 0.35
    frame.BorderSizePixel = 0
    frame.Text = ""
    frame.AutoButtonColor = false
    frame.Parent = row
    UI.addCorner(frame, UI.metrics.panelRadius)
    UI.regTheme(frame, "hover", "Content")
    UI.obbyPreviewFrame = frame

    local viewport = Instance.new("ViewportFrame")
    viewport.Name = "CourseViewport"
    viewport.Size = UDim2.new(1, -8, 1, -8)
    viewport.Position = UDim2.new(0, 4, 0, 4)
    viewport.BackgroundTransparency = 1
    viewport.BorderSizePixel = 0
    viewport.Ambient = Color3.fromRGB(180, 180, 180)
    viewport.LightColor = Color3.fromRGB(255, 255, 255)
    viewport.LightDirection = Vector3.new(-1, -1, -0.5)
    viewport.Active = false
    viewport.Parent = frame
    UI.obbyPreviewViewport = viewport

    local world = Instance.new("WorldModel")
    world.Name = "Course"
    world.Parent = viewport
    UI.obbyPreviewWorld = world

    local camera = Instance.new("Camera")
    camera.Name = "PreviewCamera"
    camera.Parent = viewport
    viewport.CurrentCamera = camera
    UI.obbyPreviewCamera = camera

    UI.obbyPreviewFallback = Instance.new("TextLabel")
    UI.obbyPreviewFallback.Name = "PreviewUnavailable"
    UI.obbyPreviewFallback.Size = UDim2.new(1, -8, 1, -8)
    UI.obbyPreviewFallback.Position = UDim2.new(0, 4, 0, 4)
    UI.obbyPreviewFallback.BackgroundTransparency = 1
    UI.obbyPreviewFallback.Text = "Preview unavailable"
    UI.obbyPreviewFallback.Font = State.uiFont
    UI.obbyPreviewFallback.TextSize = math.max(9, State.uiFontSize - 1)
    UI.obbyPreviewFallback.TextColor3 = State.theme.textSub
    UI.obbyPreviewFallback.TextWrapped = true
    UI.obbyPreviewFallback.Visible = false
    UI.obbyPreviewFallback.Parent = frame
    UI.regTheme(UI.obbyPreviewFallback, "sub")
    UI.regFont(UI.obbyPreviewFallback, math.max(9, State.uiFontSize - 1))

    UI.obbyPreviewName = Instance.new("TextLabel")
    UI.obbyPreviewName.Size = UDim2.new(1, -202, 0, 22)
    UI.obbyPreviewName.Position = UDim2.new(0, 196, 0, 46)
    UI.obbyPreviewName.BackgroundTransparency = 1
    UI.obbyPreviewName.Text = tostring(difficulty or "Hard")
    UI.obbyPreviewName.Font = State.uiFontStrong or State.uiFont
    UI.obbyPreviewName.TextSize = State.uiFontSize + 2
    UI.obbyPreviewName.TextColor3 = State.theme.text
    UI.obbyPreviewName.TextXAlignment = Enum.TextXAlignment.Left
    UI.obbyPreviewName.Parent = row
    UI.regTheme(UI.obbyPreviewName, "text")
    UI.regFont(UI.obbyPreviewName, State.uiFontSize + 2, true)

    UI.obbyPreviewSub = Instance.new("TextLabel")
    UI.obbyPreviewSub.Size = UDim2.new(1, -202, 0, 18)
    UI.obbyPreviewSub.Position = UDim2.new(0, 196, 0, 70)
    UI.obbyPreviewSub.BackgroundTransparency = 1
    UI.obbyPreviewSub.Text = ""
    UI.obbyPreviewSub.Font = State.uiFont
    UI.obbyPreviewSub.TextSize = math.max(8, State.uiFontSize - 1)
    UI.obbyPreviewSub.TextColor3 = State.theme.textSub
    UI.obbyPreviewSub.TextXAlignment = Enum.TextXAlignment.Left
    UI.obbyPreviewSub.Parent = row
    UI.regTheme(UI.obbyPreviewSub, "sub")
    UI.regFont(UI.obbyPreviewSub, math.max(8, State.uiFontSize - 1))

    -- The thumbnail is only a button. Wheel/touch scrolling belongs to Misc;
    -- only the enlarged modal owns zoom and temporarily locks the page.

    -- Lazy 3D: the card exists from the start but the course is only cloned the
    -- first time the Misc page is actually shown, so booting a fresh account
    -- never pays for a ViewportFrame model nobody has looked at yet.
    UI.buildObbyPreviewWhenShown = function()
        local pending = UI.obbyPreviewDeferred
        if pending == nil then return end
        UI.obbyPreviewDeferred = nil
        UI.updateObbyPreview(pending)
    end

    -- The card is built while its page is still hidden, so AbsoluteSize is only
    -- known later. Re-solving the framing when it becomes real (and when the
    -- window is resized) keeps the course fitted without any render loop.
    UI.trackConnection(viewport:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()
        if State.dragActive then return end
        local size, cam = UI.obbyPreviewSize, UI.obbyPreviewCamera
        if not (size and cam and cam.Parent) then return end
        local absolute = viewport.AbsoluteSize
        if absolute.X <= 0 or absolute.Y <= 0 then return end
        UI.applyObbyCamera(cam,
            UI.obbyCameraDistance(cam, size, viewport, 1.06, math.rad(26)),
            math.rad(38), math.rad(-26))
    end))

    frame.Activated:Connect(function()
        if State.dragActive then return end
        UI.openObbyPreviewModal(UI.obbyPreviewDifficulty or Settings.obstacleDifficulty)
    end)
    UI.obbyPreviewDeferred = tostring(difficulty or "Hard")
    UI.obbyPreviewName.Text = UI.obbyPreviewDeferred
    UI.obbyPreviewDifficulty = UI.obbyPreviewDeferred
    row.Size = UDim2.new(1, 0, 0, UI.OBBY_PREVIEW_H)
    row.Visible = true
    return row
end

-- ===================== OBBY PREVIEW ZOOM MODAL =====================
UI.OBBY_ZOOM_MIN = 0.45
UI.OBBY_ZOOM_MAX = 2.60

-- While the pointer sits over a preview the wheel belongs to that preview, so
-- the page underneath must not scroll at the same time. Scrolling is suspended
-- on the nearest ancestor ScrollingFrame only, and always restored on leave,
-- on destroy and on shutdown - never disabled permanently.
function UI.setPageScrollLock(owner, locked)
    UI.pageScrollLocks = UI.pageScrollLocks or {}
    if locked then
        if UI.pageScrollLocks[owner] then return end
        if UI.releasePreviewScroll then UI.releasePreviewScroll() end
        if next(UI.pageScrollLocks) == nil then
            UI.pageScrollBeforeModal = {}
            for _, page in pairs(UI.pages) do
                if page.Parent then
                    UI.pageScrollBeforeModal[page] = page.ScrollingEnabled
                    page.ScrollingEnabled = false
                end
            end
        end
        UI.pageScrollLocks[owner] = true
    else
        UI.pageScrollLocks[owner] = nil
        if next(UI.pageScrollLocks) == nil then
            for page, enabled in pairs(UI.pageScrollBeforeModal or {}) do
                if page.Parent then page.ScrollingEnabled = enabled end
            end
            UI.pageScrollBeforeModal = nil
        end
    end
end

function UI.captureScrollWithin(guiObject)
    if not guiObject then return end
    local function ancestorScroll()
        local node = guiObject.Parent
        while node and node ~= UI.screen do
            if node:IsA("ScrollingFrame") then return node end
            node = node.Parent
        end
        return nil
    end
    local suspended, previousScrolling = nil, nil
    local function release()
        if suspended and suspended.Parent then suspended.ScrollingEnabled = previousScrolling end
        suspended = nil
        if UI.scrollCaptureOwner == guiObject then UI.scrollCaptureOwner = nil end
    end
    UI.trackConnection(guiObject.MouseEnter:Connect(function()
        if State.dragActive or (UI.pageScrollLocks and next(UI.pageScrollLocks)) then return end
        local scroll = ancestorScroll()
        if not scroll then return end
        if suspended == scroll then return end
        if UI.releasePreviewScroll then UI.releasePreviewScroll() end
        suspended, previousScrolling = scroll, scroll.ScrollingEnabled
        UI.releasePreviewScroll = release
        scroll.ScrollingEnabled = false
        UI.scrollCaptureOwner = guiObject
    end))
    UI.trackConnection(guiObject.MouseLeave:Connect(release))
    UI.trackConnection(guiObject.AncestryChanged:Connect(function(_, parent)
        if not parent then release() end
    end))
    return release
end

function UI.applyObbyModalCamera()
    local camera = UI.obbyModalCamera
    if not (camera and camera.Parent) then return end
    if UI.obbyModalSize then
        UI.obbyModalBaseDistance = UI.obbyCameraDistance(camera, UI.obbyModalSize,
            UI.obbyModalViewport, 1.08, UI.obbyModalPitch, UI.obbyModalYaw)
    end
    local base = tonumber(UI.obbyModalBaseDistance) or 40
    local zoom = math.clamp(tonumber(UI.obbyModalZoom) or 1,
        UI.OBBY_ZOOM_MIN, UI.OBBY_ZOOM_MAX)
    UI.obbyModalZoom = zoom
    UI.applyObbyCamera(camera, base * zoom, UI.obbyModalYaw or 0, UI.obbyModalPitch or 0, UI.obbyModalPan)
end

function UI.loadObbyModalCourse(difficulty)
    difficulty = tostring(difficulty or "Hard")
    local viewport, world, camera = UI.obbyModalViewport, UI.obbyModalWorld, UI.obbyModalCamera
    if not (viewport and viewport.Parent and world and camera) then return false end
    -- The clone is reused while the difficulty does not change; switching
    -- difficulty destroys the previous one before building the new one.
    if UI.obbyModalDifficulty == difficulty and UI.obbyModalModel
        and UI.obbyModalModel.Parent then
        UI.applyObbyModalCamera()
        return true
    end
    UI.obbyModalModel = nil
    UI.obbyModalSize = nil
    UI.obbyModalDifficulty = difficulty
    if UI.obbyModalTitle then UI.obbyModalTitle.Text = difficulty end
    local course, size = UI.buildObbyCourseClone(difficulty, world)
    if not course then
        viewport.Visible = false
        if UI.obbyModalFallback then UI.obbyModalFallback.Visible = true end
        return false
    end
    viewport.Visible = true
    if UI.obbyModalFallback then UI.obbyModalFallback.Visible = false end
    camera.FieldOfView = 40
    UI.obbyModalModel = course
    UI.obbyModalSize = size
    UI.obbyModalBaseDistance = UI.obbyCameraDistance(camera, size, viewport, 1.08, math.rad(26))
    UI.obbyModalZoom = 1
    UI.obbyModalPan = Vector3.zero
    UI.obbyModalYaw = math.rad(38)
    UI.obbyModalPitch = math.rad(-26)
    UI.applyObbyModalCamera()
    viewport.CurrentCamera = camera
    return true
end

function UI.closeObbyPreviewModal()
    local overlay = UI.obbyModalOverlay
    if not (overlay and overlay.Parent and overlay.Visible) then return end
    UI.stopObbyOrbit()
    local box = UI.obbyModalBox
    UI.obbyModalSerial = (UI.obbyModalSerial or 0) + 1
    local serial = UI.obbyModalSerial
    local targetSize = UI.obbyModalTargetSize or (box and box.Size)
    UI.tween(overlay, 0.18, { BackgroundTransparency = 1 },
        Enum.EasingStyle.Quad, Enum.EasingDirection.In)
    local boxTween = box and targetSize and UI.tween(box, 0.18, {
        Position = UDim2.new(0.5, 0, 0.5, 8), GroupTransparency = 1,
    }, Enum.EasingStyle.Quart, Enum.EasingDirection.In) or nil
    local function finish()
        if serial ~= UI.obbyModalSerial then return end
        if overlay and overlay.Parent then overlay.Visible = false end
        UI.setPageScrollLock("obby", false)
        if box and box.Parent and targetSize then box.Size = targetSize end
    end
    if boxTween and UI.onTweenCompleted then
        UI.onTweenCompleted(boxTween, finish)
    else
        finish()
    end
end

function UI.obbyPointerMatches(owner, input, ending)
    if not owner or not input then return false end
    if owner.UserInputType == Enum.UserInputType.Touch then return input == owner end
    return input.UserInputType == (ending and owner.UserInputType or Enum.UserInputType.MouseMovement)
end

function UI.updateObbyDrag(delta, pan)
    local scale = math.max(0.001, UI.windowScale and UI.windowScale.Scale or 1)
    if pan then
        local camera, viewport = UI.obbyModalCamera, UI.obbyModalViewport
        if not (camera and viewport) then return end
        local distance = (UI.obbyModalBaseDistance or 40) * (UI.obbyModalZoom or 1)
        local units = 2 * distance * math.tan(math.rad(camera.FieldOfView) * 0.5)
            / math.max(1, viewport.AbsoluteSize.Y)
        local offset = camera.CFrame.RightVector * (-delta.X * units)
            + camera.CFrame.UpVector * (delta.Y * units)
        UI.obbyModalPan = (UI.obbyModalPan or Vector3.zero) + offset
    else
        UI.obbyModalYaw = (UI.obbyModalYaw or 0) - delta.X * 0.008 / scale
        -- Drag the course, not the camera: downward drag moves it downward.
        UI.obbyModalPitch = math.clamp((UI.obbyModalPitch or 0) - delta.Y * 0.006 / scale,
            math.rad(-78), math.rad(-4))
    end
end

function UI.stepObbyOrbit()
    if not UI.obbyOrbitDirty then return end
    UI.obbyOrbitDirty = nil
    if UI.obbyOrbitInput and not State.closed then UI.applyObbyModalCamera() end
end

function UI.addObbyTouch(input)
    local owner = UI.obbyOrbitInput
    if not owner or owner.UserInputType ~= Enum.UserInputType.Touch
        or input.UserInputType ~= Enum.UserInputType.Touch
        or input == owner or UI.obbyOrbitSecond then return false end
    UI.obbyOrbitSecond = input
    local a = Vector2.new(owner.Position.X, owner.Position.Y)
    local b = Vector2.new(input.Position.X, input.Position.Y)
    UI.obbyTouchCenter, UI.obbyTouchDistance = (a + b) / 2, (a - b).Magnitude
    return true
end

function UI.moveObbyPointer(input)
    local owner, second = UI.obbyOrbitInput, UI.obbyOrbitSecond
    if not owner then return end
    if second then
        if input ~= owner and input ~= second then return end
        local a = Vector2.new(owner.Position.X, owner.Position.Y)
        local b = Vector2.new(second.Position.X, second.Position.Y)
        local center, distance = (a + b) / 2, (a - b).Magnitude
        if UI.obbyTouchDistance and UI.obbyTouchDistance > 1 and distance > 1 then
            UI.obbyModalZoom = math.clamp((UI.obbyModalZoom or 1) * UI.obbyTouchDistance / distance,
                UI.OBBY_ZOOM_MIN, UI.OBBY_ZOOM_MAX)
        end
        if UI.obbyTouchCenter then UI.updateObbyDrag(center - UI.obbyTouchCenter, true) end
        UI.obbyTouchCenter, UI.obbyTouchDistance = center, distance
    else
        if not UI.obbyPointerMatches(owner, input, false) then return end
        local point = Vector2.new(input.Position.X, input.Position.Y)
        local delta = point - (UI.obbyOrbitLast or point)
        UI.obbyOrbitLast = point
        UI.updateObbyDrag(delta, owner.UserInputType == Enum.UserInputType.MouseButton2)
    end
    UI.obbyOrbitDirty = true
end

function UI.endObbyPointer(input)
    local owner, second = UI.obbyOrbitInput, UI.obbyOrbitSecond
    if second and (input == owner or input == second) then
        local remaining = input == owner and second or owner
        UI.obbyOrbitInput, UI.obbyOrbitSecond = remaining, nil
        UI.obbyOrbitLast = Vector2.new(remaining.Position.X, remaining.Position.Y)
        UI.obbyTouchCenter, UI.obbyTouchDistance = nil, nil
    elseif UI.obbyPointerMatches(owner, input, true) then
        UI.stopObbyOrbit()
    end
end

function UI.stopObbyOrbit()
    UI.obbyOrbitSecond, UI.obbyTouchCenter, UI.obbyTouchDistance = nil, nil, nil
    UI.obbyOrbitInput = nil
    UI.obbyOrbitDirty = nil
    UI.obbyOrbitLast = nil
    State.viewportInteracting = false
    for _, field in ipairs({ "obbyOrbitMoveConnection", "obbyOrbitEndConnection" }) do
        local connection = UI[field]
        UI[field] = nil
        if connection then
            UI.removeTrackedConnection(connection)
            pcall(function() connection:Disconnect() end)
        end
    end
end

function UI.obbyPreviewTargetSize()
    local size = UI.main and UI.main.Size
    local width = size and size.X.Offset or WIN_W
    local height = size and size.Y.Offset or WIN_H
    -- Three percent smaller than the previous modal, not three whole UI levels.
    return UDim2.fromOffset(math.max(1, math.floor((width - 36) * 0.97)),
        math.max(1, math.floor((height - 36) * 0.97)))
end

function UI.openObbyPreviewModal(difficulty)
    if State.dragActive or State.closed or UI.windowClosing then return end
    UI.setPageScrollLock("obby", true)
    difficulty = tostring(difficulty or Settings.obstacleDifficulty or "Hard")
    if UI.obbyModalOverlay and UI.obbyModalOverlay.Parent then
        UI.loadObbyModalCourse(difficulty)
        UI.animateObbyModalOpen()
        return
    end
    if not (UI.main and UI.main.Parent) then return end

    local overlay = Instance.new("TextButton")
    overlay.Name = "ObbyPreviewOverlay"
    overlay.Size = UDim2.new(1, 0, 1, 0)
    overlay.BackgroundColor3 = Color3.new(0, 0, 0)
    -- The panel behind stays readable: the modal dims it, it does not hide it.
    overlay.BackgroundTransparency = 0.55
    overlay.BorderSizePixel = 0
    overlay.Text = ""
    overlay.AutoButtonColor = false
    overlay.Active = true
    overlay.Modal = true
    overlay.Visible = false
    overlay.ZIndex = 800
    overlay.Parent = UI.main
    UI.addCorner(overlay, UI.metrics.outerRadius)
    UI.obbyModalOverlay = overlay

    local box = Instance.new("CanvasGroup")
    box.Name = "ObbyPreviewPanel"
    box.AnchorPoint = Vector2.new(0.5, 0.5)
    box.Position = UDim2.new(0.5, 0, 0.5, 0)
    box.Size = UDim2.fromOffset(1, 1)
    box.BackgroundColor3 = State.theme.panel
    -- The focused modal keeps a near-solid plate: the dimming is the overlay's
    -- job, the panel itself must not let the page rows read through it.
    box.BackgroundTransparency = math.min(UI.transparencyFor("panel", "Content") or 0, 0.10)
    box.BorderSizePixel = 0
    box.ClipsDescendants = true
    box.ZIndex = 801
    box.Parent = overlay
    UI.addCorner(box, UI.metrics.outerRadius)
    -- Exactly one outline for the whole modal.
    local boxStroke = UI.addStroke(box, UI.metrics.outerStroke, UI.metrics.outerThickness)
    boxStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.regTheme(box, "solidPanel")
    UI.obbyModalBox = box

    UI.obbyModalTitle = Instance.new("TextLabel")
    UI.obbyModalTitle.Size = UDim2.new(1, -56, 0, 30)
    UI.obbyModalTitle.Position = UDim2.fromOffset(14, 2)
    UI.obbyModalTitle.BackgroundTransparency = 1
    UI.obbyModalTitle.Text = difficulty
    UI.obbyModalTitle.Font = State.uiFontStrong or State.uiFont
    UI.obbyModalTitle.TextSize = State.uiFontSize + 2
    UI.obbyModalTitle.TextColor3 = State.theme.text
    UI.obbyModalTitle.TextXAlignment = Enum.TextXAlignment.Left
    UI.obbyModalTitle.ZIndex = 802
    UI.obbyModalTitle.Parent = box
    UI.regTheme(UI.obbyModalTitle, "text")
    UI.regFont(UI.obbyModalTitle, State.uiFontSize + 2, true)

    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.fromOffset(26, 26)
    closeBtn.Position = UDim2.new(1, -32, 0, 4)
    closeBtn.BackgroundTransparency = 1
    closeBtn.BorderSizePixel = 0
    closeBtn.Text = ""
    closeBtn.Font = State.uiFontStrong or State.uiFont
    closeBtn.TextSize = 13
    closeBtn.TextColor3 = State.theme.textSub
    closeBtn.AutoButtonColor = false
    closeBtn.ZIndex = 803
    closeBtn.Parent = box
    UI.regTheme(closeBtn, "sub")
    closeBtn.Name = "CloseObbyPreview"
    if Services.UserInputService.TouchEnabled then
        closeBtn.Size = UDim2.fromOffset(40, 40)
        closeBtn.Position = UDim2.new(1, -44, 0, 2)
    end
    UI.addCloseGlyph(closeBtn, 11)
    closeBtn.Activated:Connect(UI.closeObbyPreviewModal)

    local viewport = Instance.new("ViewportFrame")
    viewport.Name = "ZoomViewport"
    -- No control strip below: the viewport takes the whole panel under the
    -- title, with no space reserved for buttons that no longer exist.
    viewport.Size = UDim2.new(1, -24, 1, -44)
    viewport.Position = UDim2.fromOffset(12, 32)
    if Services.UserInputService.TouchEnabled then
        viewport.Position = UDim2.fromOffset(12, 44)
        viewport.Size = UDim2.new(1, -24, 1, -56)
    end
    viewport.BackgroundColor3 = State.theme.panelInner
    viewport.BackgroundTransparency = 0.25
    viewport.BorderSizePixel = 0
    viewport.Ambient = Color3.fromRGB(185, 185, 185)
    viewport.LightColor = Color3.fromRGB(255, 255, 255)
    viewport.LightDirection = Vector3.new(-1, -1, -0.5)
    viewport.Active = true
    viewport.ZIndex = 802
    viewport.Parent = box
    UI.addCorner(viewport, UI.metrics.panelRadius)
    UI.regTheme(viewport, "solidRow")
    UI.obbyModalViewport = viewport
    UI.trackConnection(viewport:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()
        if overlay.Visible then UI.applyObbyModalCamera() end
    end))
    UI.trackConnection(UI.main:GetPropertyChangedSignal("Size"):Connect(function()
        if overlay.Visible then
            UI.obbyModalTargetSize = UI.obbyPreviewTargetSize()
            box.Size = UI.obbyModalTargetSize
        end
    end))

    UI.obbyModalFallback = Instance.new("TextLabel")
    UI.obbyModalFallback.Size = UDim2.new(1, -24, 1, -44)
    UI.obbyModalFallback.Position = UDim2.fromOffset(12, 32)
    UI.obbyModalFallback.BackgroundTransparency = 1
    UI.obbyModalFallback.Text = "Preview unavailable"
    UI.obbyModalFallback.Font = State.uiFont
    UI.obbyModalFallback.TextSize = State.uiFontSize
    UI.obbyModalFallback.TextColor3 = State.theme.textSub
    UI.obbyModalFallback.Visible = false
    UI.obbyModalFallback.ZIndex = 803
    UI.obbyModalFallback.Parent = box
    UI.regTheme(UI.obbyModalFallback, "sub")
    UI.regFont(UI.obbyModalFallback)

    local world = Instance.new("WorldModel")
    world.Name = "Course"
    world.Parent = viewport
    UI.obbyModalWorld = world

    local camera = Instance.new("Camera")
    camera.Name = "ZoomCamera"
    camera.Parent = viewport
    viewport.CurrentCamera = camera
    UI.obbyModalCamera = camera

    local interaction = Instance.new("TextButton")
    interaction.Name = "PreviewInteractionSurface"
    interaction.Size = viewport.Size
    interaction.Position = viewport.Position
    interaction.BackgroundTransparency = 1
    interaction.Text = ""
    interaction.AutoButtonColor = false
    interaction.Active = true
    interaction.ZIndex = 804
    interaction.Parent = box
    UI.obbyInteractionSurface = interaction

    -- Wheel zoom is applied straight to the camera: direct, no tween at all.
    -- Wheel forward (Position.Z > 0) moves the camera CLOSER, i.e. zoom in;
    -- wheel back pulls it away. Clamped so it can neither enter the model nor
    -- retreat until nothing is visible.
    UI.trackConnection(interaction.InputChanged:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.MouseWheel or not overlay.Visible
            or UI.windowClosing or UI.minimizing then return end
        local delta = input.Position.Z
        if delta == 0 then return end
        UI.obbyModalZoom = math.clamp((tonumber(UI.obbyModalZoom) or 1)
            * (0.86 ^ delta), UI.OBBY_ZOOM_MIN, UI.OBBY_ZOOM_MAX)
        UI.applyObbyModalCamera()
    end))

    -- Orbit drag lives entirely inside the viewport: it never reaches the
    -- titlebar and never moves the main window.
    UI.trackConnection(interaction.InputBegan:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.MouseButton1
            and input.UserInputType ~= Enum.UserInputType.MouseButton2
            and input.UserInputType ~= Enum.UserInputType.Touch then
            return
        end
        if not overlay.Visible or UI.windowClosing or UI.minimizing then return end
        if UI.obbyOrbitInput then UI.addObbyTouch(input); return end
        UI.stopObbyOrbit()
        UI.obbyOrbitInput = input
        UI.obbyOrbitLast = Vector2.new(input.Position.X, input.Position.Y)
        State.viewportInteracting = true
        UI.obbyOrbitMoveConnection = UI.trackConnection(
            Services.UserInputService.InputChanged:Connect(function(moved)
                UI.moveObbyPointer(moved)
            end))
        UI.obbyOrbitEndConnection = UI.trackConnection(
            Services.UserInputService.InputEnded:Connect(function(ended)
                UI.endObbyPointer(ended)
            end))
    end))

    UI.loadObbyModalCourse(difficulty)
    UI.animateObbyModalOpen()
end

function UI.animateObbyModalOpen()
    local overlay, box = UI.obbyModalOverlay, UI.obbyModalBox
    if not (overlay and overlay.Parent and box and box.Parent) then return end
    local targetSize = UI.obbyPreviewTargetSize()
    UI.obbyModalTargetSize = targetSize
    UI.obbyModalSerial = (UI.obbyModalSerial or 0) + 1
    local serial = UI.obbyModalSerial
    box.Size = targetSize
    box.Position = UDim2.new(0.5, 0, 0.5, 8)
    box.GroupTransparency = 1
    overlay.BackgroundTransparency = 1
    overlay.Visible = true
    UI.tween(overlay, 0.16, { BackgroundTransparency = 0.55 },
        Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    local boxTween = UI.tween(box, 0.20, {
        Position = UDim2.fromScale(0.5, 0.5), GroupTransparency = 0,
        BackgroundTransparency = math.min(UI.transparencyFor("panel", "Content") or 0, 0.10),
    }, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
    if UI.onTweenCompleted then
        UI.onTweenCompleted(boxTween, function()
            if serial ~= UI.obbyModalSerial then return end
            box.Size = UI.obbyModalTargetSize or targetSize
        end)
    end
end

-- Menu deroulant a choix multiple (meme style que UI.createDropdown).
-- selected[i] = true/false ; onChange(selected) est appele a chaque clic.
function UI.createMultiDropdown(parent, title, options, selected, onChange)
    local touchLayout = Services.UserInputService.TouchEnabled
    local headerHeight = touchLayout and 40 or 28
    local optionHeight = touchLayout and 36 or 24
    local listHeight = #options * (optionHeight + 3) + 8
    local open = false

    local row = UI.rowBase(parent, "Content", 28)
    row.ClipsDescendants = true
    row.ZIndex = 40

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.48, -8, 0, headerHeight)
    label.Position = UDim2.new(0, 8, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = title
    label.Font = State.uiFont
    label.TextSize = State.uiFontSize
    label.TextColor3 = State.theme.text
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextTruncate = Enum.TextTruncate.AtEnd
    label.ZIndex = 61
    label.Parent = row
    UI.regTheme(label, "text")
    UI.regFont(label)

    local trigger = Instance.new("TextButton")
    trigger.Size = UDim2.new(0, 125, 0, headerHeight - 8)
    trigger.Position = UDim2.new(1, -133, 0, 4)
    trigger.BackgroundColor3 = State.theme.panelHover
    trigger.BorderSizePixel = 0
    trigger.Text = ""
    trigger.AutoButtonColor = false
    trigger.ZIndex = 62
    trigger.Parent = row
    UI.addCorner(trigger, UI.metrics.controlRadius)
    local triggerStroke = UI.addStroke(trigger, UI.metrics.controlStroke, 1)
    triggerStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.regTheme(trigger, "hover", "Content")

    local value = Instance.new("TextLabel")
    value.Size = UDim2.new(1, -24, 1, 0)
    value.Position = UDim2.new(0, 6, 0, 0)
    value.BackgroundTransparency = 1
    value.Text = ""
    value.Font = State.uiFont
    value.TextSize = State.uiFontSize
    value.TextColor3 = State.theme.text
    value.TextXAlignment = Enum.TextXAlignment.Left
    value.TextTruncate = Enum.TextTruncate.AtEnd
    value.ZIndex = 63
    value.Parent = trigger
    UI.regTheme(value, "text")
    UI.regFont(value)

    local arrow = UI.chevron(trigger, 63)
    arrow.Position = UDim2.new(1, -9, 0.5, 0)

    local function refreshSummary()
        local picked = {}
        for i = 1, #options do
            if selected[i] then picked[#picked + 1] = i end
        end
        local text
        if #picked == 0 then
            text = "None"
        elseif #picked == #options then
            text = "All (" .. #options .. ")"
        else
            text = table.concat(picked, ", ")
        end
        value.Text = text
    end

    local list = Instance.new("Frame")
    list.Size = UDim2.new(1, -12, 0, listHeight)
    list.Position = UDim2.new(0, 6, 0, headerHeight + 2)
    list.BackgroundColor3 = State.theme.panelInner
    list.BackgroundTransparency = UI.areaTransparent("Content") and 0.06 or 0
    list.BorderSizePixel = 0
    list.ZIndex = 62
    list.Parent = row
    UI.addCorner(list, UI.metrics.controlRadius)
    local listStroke = UI.addStroke(list, UI.metrics.menuStroke, UI.metrics.menuThickness)
    listStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    UI.regTheme(list, "solidRow")
    UI.addPadding(list, 4, 5, 4, 5)
    local listLayout = Instance.new("UIListLayout")
    listLayout.SortOrder = Enum.SortOrder.LayoutOrder
    listLayout.Padding = UDim.new(0, 3)
    listLayout.Parent = list

    for i, name in ipairs(options) do
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, 0, 0, optionHeight)
        btn.BackgroundColor3 = State.theme.panelHover
        btn.BackgroundTransparency = 1
        btn.BorderSizePixel = 0
        btn.Text = ""
        btn.AutoButtonColor = false
        btn.LayoutOrder = i
        btn.ZIndex = 63
        btn.Parent = list
        UI.addCorner(btn, 4)

        local optLabel = Instance.new("TextLabel")
        optLabel.Size = UDim2.new(1, -44, 1, 0)
        optLabel.Position = UDim2.new(0, 6, 0, 0)
        optLabel.BackgroundTransparency = 1
        optLabel.Text = name
        optLabel.Font = State.uiFont
        optLabel.TextSize = State.uiFontSize
        optLabel.TextColor3 = State.theme.text
        optLabel.TextXAlignment = Enum.TextXAlignment.Left
        optLabel.TextTruncate = Enum.TextTruncate.AtEnd
        optLabel.ZIndex = 64
        optLabel.Parent = btn
        UI.regTheme(optLabel, "text")
        UI.regFont(optLabel)

        local pill = Instance.new("Frame")
        pill.Size = UDim2.new(0, 28, 0, 15)
        pill.Position = UDim2.new(1, -34, 0.5, -7.5)
        pill.BorderSizePixel = 0
        pill.ZIndex = 64
        pill.Parent = btn
        UI.addCorner(pill, 8)

        local knob = Instance.new("Frame")
        knob.Size = UDim2.new(0, 11, 0, 11)
        knob.BorderSizePixel = 0
        knob.ZIndex = 65
        knob.Parent = pill
        UI.addCorner(knob, 6)

        local function draw(animated)
            local on = selected[i] == true
            local pos = on and UDim2.new(1, -13, 0.5, -5.5) or UDim2.new(0, 2, 0.5, -5.5)
            local pc = on and State.theme.accent or State.theme.panelHover
            local kc = on and State.theme.accentText or State.theme.knob
            if animated then
                UI.tween(pill, 0.16, { BackgroundColor3 = pc })
                UI.tween(knob, 0.16, { Position = pos, BackgroundColor3 = kc })
            else
                pill.BackgroundColor3 = pc
                knob.BackgroundColor3 = kc
                knob.Position = pos
            end
        end
        UI.regTheme(pill, "togglePill", nil, function() return selected[i] == true end)
        UI.regTheme(knob, "toggleKnob", nil, function() return selected[i] == true end)
        draw(false)

        btn.MouseEnter:Connect(function()
            if State.dragActive then return end
            UI.tween(btn, UI.metrics.hoverTime, { BackgroundTransparency = 0.5 })
        end)
        btn.MouseLeave:Connect(function()
            if State.dragActive then return end
            UI.tween(btn, UI.metrics.hoverTime, { BackgroundTransparency = 1 })
        end)
        btn.Activated:Connect(function()
            if State.dragActive then return end
            selected[i] = not (selected[i] == true)
            draw(true)
            refreshSummary()
            if onChange then onChange(selected) end
        end)
    end
    refreshSummary()

    local api = { row = row, trigger = trigger }
    function api.isOpen()
        return open
    end
    function api.open()
        if open then return end
        if State.openDropdown and State.openDropdown ~= api and State.openDropdown.close then
            State.openDropdown.close()
        end
        State.openDropdown = api
        open = true
        row.ZIndex = 60
        UI.tween(row, 0.16, { Size = UDim2.new(1, 0, 0, headerHeight + 4 + listHeight) },
            Enum.EasingStyle.Sine, Enum.EasingDirection.Out)
        UI.tween(arrow, 0.14, { Rotation = 180 }, Enum.EasingStyle.Sine, Enum.EasingDirection.Out)
    end
    function api.close()
        if not open then return end
        open = false
        if State.openDropdown == api then State.openDropdown = nil end
        row.ZIndex = 40
        UI.tween(row, 0.14, { Size = UDim2.new(1, 0, 0, headerHeight) },
            Enum.EasingStyle.Sine, Enum.EasingDirection.InOut)
        UI.tween(arrow, 0.12, { Rotation = 0 }, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut)
    end
    trigger.Activated:Connect(function()
        if open then api.close() else api.open() end
    end)
    return row, api
end

local function buildPages()
    local auto = UI.pages.Auto
    UI.sectionTitle(auto, "AUTOMATION")
    UI.createToggle(auto, "Auto Merge", Settings.processGrid, function(v)
        Settings.processGrid = v
        Stats.saveSettings()
        UI.log("Auto Merge " .. (v and "ON" or "OFF"))
    end)
    UI.createToggle(auto, "Auto Pickup", Settings.collectDrops, function(v)
        Settings.collectDrops = v
        if not v then
            State.pickupQueue, State.pickupQueued = {}, {}
            State.pickupDeferredQueue, State.pickupDeferredKeys = {}, {}
            State.pickupWakePending = false
            State.pickupWakeQueued = false
        elseif State.schedulePickupFolderScan then
            State.pickupSeedEpoch = (State.pickupSeedEpoch or 0) + 1
            State.schedulePickupFolderScan()
            if State.requestPickupWake then State.requestPickupWake("toggle-on") end
        end
        Stats.saveSettings()
        UI.log("Auto Pickup " .. (v and "ON" or "OFF"))
    end)
    UI.createToggle(auto, "Auto Orders", Settings.completeTasks, function(v)
        Settings.completeTasks = v
        if State.invalidateFeatureUiCache then State.invalidateFeatureUiCache("order") end
        Stats.saveSettings()
        UI.log("Auto Orders " .. (v and "ON" or "OFF"))
    end)
    UI.createToggle(auto, "Merge Event", Settings.mergeEvent, function(v)
        State.eventSchedulerGeneration = (State.eventSchedulerGeneration or 0) + 1
        Settings.mergeEvent = v
        State.eventGridCache = nil
        State.eventSnapshotCache = nil
        State.eventNextMergeAt = nil
        State.eventMergeYieldToMain = false
        if v then State.sharedMergeTurn = "event" end
        if v then
            -- Preserve concrete fired/pending tombstones across a quick OFF/ON.
            -- The next fresh snapshot confirms, expires, or rearms them; clearing
            -- here could duplicate a Remote before its replica mutation arrives.
            State.eventDiagSeen = nil
            State.eventDiagCount = 0
            State.eventLastDiagFingerprint = nil
            if State.scheduleEventGridStep then
                State.scheduleEventGridStep("toggle-on", 0, false)
            elseif State.requestEventGridWake then
                State.requestEventGridWake("toggle-on")
            end
        else
            State.eventGridBusy = false
            State.eventGridBusyGeneration = nil
            State.eventWakePending = false
            State.eventWakeQueued = false
            State.eventQueuedRevisionDirty = false
            State.eventPendingRevisionDirty = false
            State.eventFrameStepQueued = false
            State.eventFrameStepAt = nil
            State.eventFrameStepReason = nil
            State.eventFrameStepSameRevision = nil
            State.eventPendingDeadlineExpired = nil
        end
        Stats.saveSettings()
        UI.log("Merge Event " .. (v and "ON" or "OFF"))
    end)
    UI.createToggle(auto, "Auto Build", Settings.constructBuilding, function(v)
        Settings.constructBuilding = v
        Stats.saveSettings()
        if v then
            State.warnedBuildHoldMissing = nil
        end
        task.defer(function()
            if not runIsCurrent() then return end
            if processBuild then
                safeCall("BuildImmediate", processBuild)
            end
        end)
        UI.log("Auto Build " .. (v and "ON" or "OFF"))
    end)
    UI.createToggle(auto, "Auto Tip Jar", Settings.autoTipJar, function(v)
        Settings.autoTipJar = v
        if v then
            -- Re-arm the fill edge so enabling while the jar is already full fires once.
            State.tipJarWasFull = false
            State.tipJarFullSig = nil
        end
        Stats.saveSettings()
        UI.log("Auto Tip Jar " .. (v and "ON" or "OFF"))
    end)
    UI.createToggle(auto, "Auto Teleport Energy", Settings.energyTP, function(v)
        State.setEnergyTP(v)
        Stats.saveSettings()
        UI.log("Auto Teleport Energy " .. (v and "ON" or "OFF"))
    end)
    do
        local posOptions, picked = {}, {}
        for i = 1, 6 do posOptions[i] = "Position " .. i end
        for _, n in ipairs(Settings.energyTPSelected or {}) do picked[n] = true end
        UI.createMultiDropdown(auto, "TP Positions", posOptions, picked, function(sel)
            local list = {}
            for i = 1, 6 do
                if sel[i] then list[#list + 1] = i end
            end
            Settings.energyTPSelected = list
            Stats.saveSettings()
        end)
    end
    UI.createNumber(auto, "TP Wait Before E (s)", Settings.energyTPWaitBefore, 1, 600, function(v)
        Settings.energyTPWaitBefore = v
        Stats.saveSettings()
    end)
    UI.createNumber(auto, "TP Wait After E (s)", Settings.energyTPWaitAfter, 1, 600, function(v)
        Settings.energyTPWaitAfter = v
        Stats.saveSettings()
    end)
    UI.createNumber(auto, "TP Cycle Pause (min)", Settings.energyTPInterval, 1, 120, function(v)
        Settings.energyTPInterval = v
        Stats.saveSettings()
    end)
    local energyTPStatusRow = UI.rowBase(auto, "Content", 26)
    UI.energyTPStatus = Instance.new("TextLabel")
    UI.energyTPStatus.Size = UDim2.new(1, -16, 1, 0)
    UI.energyTPStatus.Position = UDim2.new(0, 8, 0, 0)
    UI.energyTPStatus.BackgroundTransparency = 1
    UI.energyTPStatus.Text = Settings.energyTP and "Starting..." or "Off"
    UI.energyTPStatus.Font = State.uiFont
    UI.energyTPStatus.TextSize = State.uiFontSize
    UI.energyTPStatus.TextColor3 = State.theme.textSub
    UI.energyTPStatus.TextXAlignment = Enum.TextXAlignment.Left
    UI.energyTPStatus.TextTruncate = Enum.TextTruncate.AtEnd
    UI.energyTPStatus.Parent = energyTPStatusRow
    UI.regTheme(UI.energyTPStatus, "sub")
    UI.regFont(UI.energyTPStatus)
    UI.separator(auto)
    UI.sectionTitle(auto, "MERGE MODE")
    -- Preserve the balanced planner; Reward is no longer a selectable mode.
    local modeIndex = not Settings.smartProcessing and 1 or 2
    UI.createDropdown(auto, "Mode", { "Normal", "Smart" }, modeIndex, function(_, value)
        Settings.smartProcessing = value ~= "Normal"
        Settings.orderStrategy = "Balanced"
        if State.invalidateOrderPlan then State.invalidateOrderPlan("smart-mode") end
        Stats.saveSettings()
        UI.log("Mode: " .. value)
    end)
    UI.createDropdown(
        auto,
        "Order Focus",
        { "1 Order", "2 Orders", "3 Orders", "4 Orders" },
        math.clamp(tonumber(Settings.orderFocus) or 2, 1, 4),
        function(i, value)
            Settings.orderFocus = math.clamp(tonumber(i) or 2, 1, 4)
            -- Invalidate the cached order demand immediately so all demand
            -- consumers follow the new focus on the next cycle.
            State.cachedOrderDemand = nil
            State.cachedOrderDemandFocus = nil
            State.cachedSelectedOrders = nil
            State.selectedOrders = {}
            State.orderProductionCursor = 1
            State.lastOrderDemandBuild = 0
            if State.invalidateOrderPlan then State.invalidateOrderPlan("focus") end
            Stats.saveSettings()
            UI.log("Order Focus: " .. value)
        end
    )
    UI.createNumber(auto, "Merge Speed", Settings.mergeSpeed or 5, 1, 10, function(v)
        Settings.mergeSpeed = v
        Stats.saveSettings()
    end)
    UI.createNumber(auto, "Order Speed", Settings.orderSpeed or 5, 1, 10, function(v)
        Settings.orderSpeed = v
        Stats.saveSettings()
    end)

    -- Boot pacing: pages build hundreds of instances; a yield between pages
    -- spreads the work over frames instead of one giant startup spike (the
    -- single-frame burst could hang/crash weaker clients at script launch).
    task.wait()
    if not runIsCurrent() then return end
    local misc = UI.pages.Misc
    UI.sectionTitle(misc, "TOOLS")
    UI.createToggle(misc, "Anti AFK", Settings.antiAfk, function(v)
        Settings.antiAfk = v
        Stats.saveSettings()
        updateAntiAfk()
    end)
    UI.createToggle(misc, "Auto Inbox", Settings.claimInbox, function(v)
        Settings.claimInbox = v
        Stats.saveSettings()
    end)
    UI.createToggle(misc, "Auto Break Bubbles", Settings.clearBubbles, function(v)
        Settings.clearBubbles = v
        Stats.saveSettings()
    end)
    UI.separator(misc)
    UI.sectionTitle(misc, "PLAYER SPEED")
    UI.createNumber(misc, "WalkSpeed", Settings.walkSpeed or 16, 1, 100, function(v)
        Settings.walkSpeed = v
        Stats.saveSettings()
    end)
    UI.separator(misc)
    UI.sectionTitle(misc, "REWARDS")
    UI.createToggle(misc, "Auto Spin", Settings.spinReward, function(v)
        State.spinToggleGeneration = (State.spinToggleGeneration or 0) + 1
        if State.cancelSpinClockWake then
            State.cancelSpinClockWake()
        else
            State.spinClockToken = (State.spinClockToken or 0) + 1
            State.spinClockDue = nil
        end
        Settings.spinReward = v
        State.cancelTaskField("spinPendingTask")
        if State.invalidateFeatureUiCache then State.invalidateFeatureUiCache("spin") end
        UI.spinDiagLast, UI.spinDiagCount = nil, 0
        if v then
            if State.spinGroupEligible == false then
                State.spinGroupId, State.spinGroupEligible = nil, nil
            end
            if State.ensureSpinUiWatch then State.ensureSpinUiWatch(true) end
            if State.requestSpinWake then State.requestSpinWake("toggle-on") end
        else
            -- Keep the identity across OFF/ON, but cancel its physical timeout.
            -- A late LastSpin mutation will still be reconciled when enabled.
            if State.spinPending then State.spinPending.toggleGeneration = State.spinToggleGeneration end

            if State.clearSpinUiWatch then State.clearSpinUiWatch() end
        end
        Stats.saveSettings()
    end)
    UI.createToggle(misc, "Auto Daily Reward", Settings.dailyReward, function(v)
        Settings.dailyReward = v
        -- Cancels any older multi-claim task without releasing its in-flight guard.
        -- A quick OFF/ON therefore cannot overlap two generations.
        State.dailyToggleGeneration = (State.dailyToggleGeneration or 0) + 1
        State.dailyDiagLastByKey = nil      -- fresh full diagnostic report on toggle
        State.dailyStateDiagCount = 0
        State.dailyGuiScanAt = nil          -- re-arm the background Daily Prizes UI scan
        State.dailyGuiIdx, State.dailyGuiEv = {}, {}
        State.dailyGuiUnavailableSlots, State.dailyGuiNegativeAt = {}, nil
        State.dailyScanIdleStreak = nil     -- full-tree scan backoff restarts from 6s
        State.dailyKeysCensusDone = nil     -- reprint the one-shot data-keys map
        if not v then
            Daily.cancelWake()
            Daily.clearPanelWatch(false)
        elseif not Daily.nativeSnapshot(Data.LocalData and Data.LocalData.DataReplica and Data.LocalData.DataReplica.Data) then
            local known = Daily.resolveKnownPanelRoot and Daily.resolveKnownPanelRoot() or State.dailyContRoot
            if known and known.Parent then Daily.watchPanel(known) end
        end
        for _, key in ipairs(State.keySnapshot(Limiter.nextAt)) do
            if tostring(key):find("^Reward:Daily:") then
                Limiter.nextAt[key] = nil
            end
        end
        if v then
            -- One immediate state check on enable. claimSweep only fires if a reward is
            -- actually claimable; otherwise it just logs a capped diagnostic. No burst.
            Daily.requestWake("toggle-on")
        end
        Stats.saveSettings()
    end)
    UI.createToggle(misc, "Auto Obby", Settings.handleObstacleCourse, function(v)
        State.obbyToggleGeneration = (State.obbyToggleGeneration or 0) + 1
        Settings.handleObstacleCourse = v
        if State.invalidateFeatureUiCache then State.invalidateFeatureUiCache("obby") end
        Stats.saveSettings()
        if v then
            if State.ensureObbyUiWatch then State.ensureObbyUiWatch(true) end
            if State.ensureObbyWorldWatch then State.ensureObbyWorldWatch() end
            if State.requestObbyWake then State.requestObbyWake("toggle-on", false) end
        else
            if State.cancelObbyClockWake then State.cancelObbyClockWake() end
            if State.cancelObbyCompletion then State.cancelObbyCompletion("toggle-off") end
            if State.clearObbyUiWatch then State.clearObbyUiWatch() end
        end
    end)
    local obbyDifficultyOptions = obbyDifficultyChoices()
    local _, obbyDifficultyDropdown = UI.createDropdown(
        misc,
        "Obby Difficulty",
        obbyDifficultyOptions,
        table.find(obbyDifficultyOptions, Settings.obstacleDifficulty)
            or table.find(obbyDifficultyOptions, "Hard") or 1,
        function(_, v)
            Settings.obstacleDifficulty = v
            State.obbyFailedSignature = nil
            UI.updateObbyPreview(v)
            Stats.saveSettings()
            if Settings.handleObstacleCourse and State.requestObbyWake then
                if State.cancelObbyClockWake then State.cancelObbyClockWake() end
                State.requestObbyWake("difficulty-changed", false)
            end
        end
    )
    obbyDifficultyDropdown.centerOptions = true
    obbyDifficultyDropdown.optionAlignment = Enum.TextXAlignment.Center
    UI.createObbyPreview(misc, Settings.obstacleDifficulty)
    UI.separator(misc)
    UI.sectionTitle(misc, "MERCHANT")
    local merchantStatusCard = UI.rowBase(misc, "Content", 26)
    UI.vendorStatusDot = Instance.new("Frame")
    UI.vendorStatusDot.Size = UDim2.new(0, 7, 0, 7)
    UI.vendorStatusDot.Position = UDim2.new(0, 8, 0.5, -3.5)
    UI.vendorStatusDot.BackgroundColor3 = Settings.vendorAutoFree and (State.theme.tlYellow or State.theme.accent) or State.theme.textSub
    UI.vendorStatusDot.BorderSizePixel = 0
    UI.vendorStatusDot.Parent = merchantStatusCard
    UI.addCorner(UI.vendorStatusDot, 4)
    UI.vendorStatus = Instance.new("TextLabel")
    UI.vendorStatus.Size = UDim2.new(1, -28, 1, 0)
    UI.vendorStatus.Position = UDim2.new(0, 22, 0, 0)
    UI.vendorStatus.BackgroundTransparency = 1
    UI.vendorStatus.Text = Settings.vendorAutoFree and "Scanning" or "Off"
    UI.vendorStatus.Font = State.uiFont
    UI.vendorStatus.TextSize = State.uiFontSize
    UI.vendorStatus.TextColor3 = State.theme.text
    UI.vendorStatus.TextXAlignment = Enum.TextXAlignment.Left
    UI.vendorStatus.TextTruncate = Enum.TextTruncate.AtEnd
    UI.vendorStatus.Parent = merchantStatusCard
    UI.regTheme(UI.vendorStatus, "text")
    UI.regFont(UI.vendorStatus)
    UI.createToggle(misc, "Auto-buy Free Items", Settings.vendorAutoFree, function(v)
        Settings.vendorAutoFree = v
        if State.invalidateFeatureUiCache then State.invalidateFeatureUiCache("vendor") end
        Stats.saveSettings()
        setVendorAutoFreeStatus(v and "scanning" or "off")
        scheduleVendorDropdownRefresh(0.05)
    end)
    local vendorDD
    local _, returnedDD = UI.createDropdown(misc, "Item to buy", { "No items" }, 1, function(_, value)
        Settings.vendorSelectedItem = value
        local dd = vendorDD or UI.vendorDropdown
        if dd and dd.lastSelectedMeta and dd.lastSelectedMeta.key then
            Settings.vendorSelectedItemKey = dd.lastSelectedMeta.key
        elseif dd and dd.optionMeta and dd.optionMeta[value] and dd.optionMeta[value].key then
            Settings.vendorSelectedItemKey = dd.optionMeta[value].key
        else
            Settings.vendorSelectedItemKey = nil
        end
        Stats.saveSettings()
    end)
    vendorDD = returnedDD
    if vendorDD then
        vendorDD.quantityInputs = true
    end
    UI.vendorDropdown = vendorDD
    UI.vendorButton = UI.createButton(misc, State.vendorActive and "Stop Merchant" or "Start Merchant", function()
        -- Commit selected item's quantity before toggling
        if UI.vendorDropdown and UI.vendorDropdown.commitSelectedQuantity then
            UI.vendorDropdown.commitSelectedQuantity()
        end

        State.vendorActive = not State.vendorActive
        Settings.vendorActive = State.vendorActive
        if State.invalidateFeatureUiCache then State.invalidateFeatureUiCache("vendor") end
        if State.vendorActive then
            State.vendorBuyCounts = {}
            if buyFreeVendorOffers then
                task.defer(function()
                    if not runIsCurrent() then return end
                    pcall(buyFreeVendorOffers)
                end)
            end
        end
        Stats.saveSettings()
        UI.vendorButton.Text = State.vendorActive and "Stop Merchant" or "Start Merchant"
        scheduleVendorDropdownRefresh(0.05)
        UI.log("Merchant " .. (State.vendorActive and "ON" or "OFF"))
    end)

    -- Refresh the dropdown from live merchant data whenever it is opened, so a manual
    -- in-game purchase can never leave a stale/bought-out offer selectable.
    if vendorDD and type(vendorDD.open) == "function" then
        local rawVendorOpen = vendorDD.open
        vendorDD.open = function(...)
            pcall(refreshVendorDropdown)
            return rawVendorOpen(...)
        end
    end
    -- Merchant live-sync: refresh only when the replicated merchant signature actually
    -- changes (manual purchase, stock change, window refresh), on a light interval. No
    -- per-frame scan, no constant UI rebuild.
    State.startVendorLiveSync = function()
        if State.vendorLiveSyncStarted or State.closed then return end
        State.vendorLiveSyncStarted = true
        local scheduledRunId = RUN_ID
        task.spawn(function()
            while not State.closed and (not _G or _G.MergeShopRunId == scheduledRunId) do
                local dropdownOpen = UI.vendorDropdown and UI.vendorDropdown.isOpen
                    and UI.vendorDropdown.isOpen() or false
                if UI.screen and UI.screen.Parent and UI.vendorDropdown
                    and (Settings.vendorAutoFree or State.vendorActive or dropdownOpen) then
                    local sig = vendorMerchantSignature and vendorMerchantSignature() or nil
                    if sig and sig ~= State.vendorOfferSig then
                        State.vendorOfferSig = sig
                        scheduleVendorDropdownRefresh(0.05)
                    end
                end
                task.wait(0.8)
            end
        end)
    end

    task.wait()    -- boot pacing (see note above)
    if not runIsCurrent() then return end
    local stats = UI.pages.Stats
    UI.sectionTitle(stats, "STATS", "statSection", 11)
    UI.statCard(stats, "energy", "Energy")
    UI.statCard(stats, "coins", "Coins")
    UI.statCard(stats, "gems", "Gems")
    UI.statCard(stats, "runtime", "Game Session")
    UI.separator(stats)
    UI.sectionTitle(stats, "SPENT", "statSection", 11)
    UI.statCard(stats, "energySpent", "Energy Spent")
    UI.statCard(stats, "coinsSpent", "Coins Spent")
    UI.statCard(stats, "gemsSpent", "Gems Spent")

    task.wait()    -- boot pacing (see note above)
    if not runIsCurrent() then return end
    local settingsPage = UI.pages.Settings
    UI.sectionTitle(settingsPage, "APPEARANCE")
    local themeNames = {}
    for i, t in ipairs(THEMES) do
        themeNames[i] = t.name
    end
    UI.createDropdown(settingsPage, "Theme", themeNames, Settings.themeIndex, function(i)
        Settings.themeIndex = i
        Settings.themeName = THEMES[i].name
        State.theme = clone(THEMES[i].colors)
        Stats.saveSettings()
        UI.applyTheme()
        UI.log("Theme: " .. themeNames[i])
    end)
    local transparencyOptions = { "None", "Sidebar", "Content", "Both" }
    local transparencyIndex = ({ None = 1, Sidebar = 2, Content = 3, Both = 4 })[Settings.transparencyMode] or 4
    UI.createDropdown(settingsPage, "Transparency", transparencyOptions, transparencyIndex, function(_, value)
        Settings.transparencyMode = TRANSPARENCY_SET[value] and value or "Both"
        Settings.transparency = Settings.transparencyMode ~= "None"
        Stats.saveSettings()
        UI.applyTheme()
    end)
    UI.separator(settingsPage)
    UI.sectionTitle(settingsPage, "FONT")
    UI.createDropdown(settingsPage, "UI Font", FONT_LIST, Settings.uiFontIndex, function(i)
        Settings.uiFontIndex = i
        State.uiFontName = FONT_LIST[i]
        State.uiFont = resolveFont(State.uiFontName, false)
        State.uiFontStrong = resolveFont(State.uiFontName, true)
        Stats.saveSettings()
        UI.applyFont()
        UI.log("Font: " .. FONT_LIST[i])
    end)
    UI.createNumber(settingsPage, "Font Size", Settings.uiFontSize, 8, 18, function(v)
        Settings.uiFontSize = v
        State.uiFontSize = v
        Stats.saveSettings()
        UI.applyFont()
    end)
    UI.separator(settingsPage)
    UI.sectionTitle(settingsPage, "SERVER")
    UI.createNumber(settingsPage, "Server Size", Settings.customMaxPlayers or 6, 1, 6, function(v)
        Settings.customMaxPlayers = math.clamp(v, 1, 6)
        Stats.saveSettings()
    end)

    UI.createButton(settingsPage, "Hop Server", function()
        task.spawn(function()
            if not runIsCurrent() then return end
            local function setServerStatus(text)
                if UI.status then
                    UI.status.Text = ""
                end
            end
            local function currentPing()
                local ok, ping = pcall(function()
                    return math.floor((player and player:GetNetworkPing() or 0) * 1000)
                end)
                return ok and ping or nil
            end
            local function playerTarget()
                local wanted = math.clamp(tonumber(Settings.customMaxPlayers) or 6, 1, 6)
                return wanted, wanted
            end
            local function rememberServer(id)
                if not id or id == "" then
                    return
                end
                Settings.recentServerIds = Settings.recentServerIds or {}
                Settings.recentServerIds[id] = os.time()
                for _, serverId in ipairs(State.keySnapshot(Settings.recentServerIds)) do
                    local seenAt = Settings.recentServerIds[serverId]
                    if os.time() - (tonumber(seenAt) or 0) > 3600 then
                        Settings.recentServerIds[serverId] = nil
                    end
                end
                State.recentServers = Settings.recentServerIds
            end
            setServerStatus("Fetching servers...")
            rememberServer(game.JobId)
            local servers, cursor = {}, ""
            local targetPlayers, maxPlayersWanted = playerTarget()
            -- Instant feedback: the page fetches below can take seconds (plus 429
            -- retries); the click must be acknowledged immediately, not after.
            UI.showNotification("Server Hop", "Searching " .. tostring(targetPlayers) .. "-player servers...", 2.5)
            UI.log("[Server] scanning for " .. tostring(targetPlayers) .. "-player servers...", "Server")
            -- Ascending = emptiest servers first. For high targets that order
            -- can exhaust the page cap before ever reaching fuller servers --
            -- exactly the "found them once, then nothing" flakiness -- so hunt
            -- from the populated end instead (full servers are excluded by the
            -- API filter and by the free-slot check below).
            local sortOrder = targetPlayers >= 4 and "Desc" or "Asc"
            -- games.roblox.com rate-limits aggressively (HTTP 429): a second
            -- hop right after the first used to die on it silently and report
            -- a fake "no server found". Every page now retries with a backoff,
            -- pages are spaced out, and an API failure is reported as such --
            -- never disguised as an empty result.
            local pagesFetched, apiFailed = 0, false
            for _ = 1, 8 do
                local url = "https://games.roblox.com/v1/games/"
                    .. game.PlaceId
                    .. "/servers/Public?sortOrder=" .. sortOrder
                    .. "&excludeFullGames=true&limit=100"
                    .. (cursor ~= "" and ("&cursor=" .. cursor) or "")
                local decoded
                for attempt = 1, 3 do
                    decoded = nil
                    local ok, resp = pcall(function()
                        return game:HttpGet(url)
                    end)
                    if not runIsCurrent() then return end
                    if ok and type(resp) == "string" then
                        local parsed
                        local okDecode = pcall(function()
                            parsed = Services.HttpService:JSONDecode(resp)
                        end)
                        if okDecode and type(parsed) == "table" and parsed.data then
                            decoded = parsed
                            break
                        end
                    end
                    if attempt < 3 then
                        task.wait(1.2 * attempt)
                        if not runIsCurrent() then return end
                    end
                end
                if not decoded then
                    apiFailed = true
                    break
                end
                pagesFetched = pagesFetched + 1
                for _, sv in ipairs(decoded.data) do
                    servers[#servers + 1] = sv
                end
                cursor = decoded.nextPageCursor
                if not cursor or cursor == "" then
                    break
                end
                task.wait(0.25)
                if not runIsCurrent() then return end
            end
            if not runIsCurrent() then return end
            local filtered = {}
            local now = os.time()
            for _, sv in ipairs(servers) do
                local recentAt = sv.id and Settings.recentServerIds and Settings.recentServerIds[sv.id]
                local recentlyLeft = recentAt and now - recentAt < 600
                -- Server Size is an EXACT target, not a preference: only servers with
                -- precisely the configured player count (and at least one free slot)
                -- qualify. No fallback to other player counts, never a full server.
                if
                    sv.id
                    and sv.id ~= game.JobId
                    and not recentlyLeft
                    and sv.playing
                    and sv.maxPlayers
                    and sv.maxPlayers - sv.playing >= 1
                    and sv.playing == targetPlayers
                then
                    filtered[#filtered + 1] = sv
                end
            end
            local pingNow = currentPing()
            if #filtered == 0 then
                if apiFailed and #servers == 0 then
                    -- Nothing was scanned at all: that is an API problem, not
                    -- "no server with N players". Tell the truth so a retry in
                    -- ~30s is the obvious move.
                    setServerStatus("Server list busy, retry shortly")
                    UI.log("[Server] server-list API unavailable (rate limit?) -- retry in ~30s", "Server", "WARN")
                    UI.showNotification("Server Hop", "Roblox server list busy - retry in a moment", 3)
                else
                    setServerStatus("No exact server found")
                    UI.log(string.format(
                        "[Server] no exact match: scanned %d servers / %d pages for %d players%s",
                        #servers, pagesFetched, targetPlayers,
                        apiFailed and " (list truncated by API)" or ""), "Server")
                    UI.showNotification("Server Hop", "No exact server found for " .. tostring(targetPlayers) .. " players", 3)
                end
                return
            end
            -- Every candidate already has exactly targetPlayers players: order by
            -- ping when available (servers without ping go last), then stable id.
            table.sort(filtered, function(a, b)
                local ap, bp = tonumber(a.ping), tonumber(b.ping)
                if ap and bp and ap ~= bp then
                    return ap < bp
                end
                if ap and not bp then
                    return true
                end
                if bp and not ap then
                    return false
                end
                return tostring(a.id) < tostring(b.id)
            end)
            local target = filtered[1]
            rememberServer(target.id)
            Stats.saveRuntimeProgress(true)
            Stats.saveSettings()
            local pingText = tostring(math.floor(tonumber(target.ping) or pingNow or 0)) .. " ms"
            local playersText = tostring(target.playing or "?") .. " / " .. tostring(target.maxPlayers or "?")
            setServerStatus("Teleporting | Players: " .. playersText .. " | Ping: " .. pingText)
            UI.log("[Server] hop initiated | players " .. playersText .. " | ping " .. pingText, "Server")
            UI.showNotification("Server Hop", "Players: " .. playersText .. " | Ping: " .. pingText, 3)
            task.wait(2)
            if not runIsCurrent() then return end
            pcall(function()
                Services.TeleportService:TeleportToPlaceInstance(game.PlaceId, target.id, player)
            end)
        end)
    end)
    UI.createButton(settingsPage, "Rejoin Server", function()
        UI.showNotification("Rejoining...", "", 2)
        Stats.saveRuntimeProgress(true)
        task.wait(0.5)
        if not runIsCurrent() then return end
        pcall(function()
            Services.TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, player)
        end)
    end)
    UI.separator(settingsPage)
    UI.sectionTitle(settingsPage, "INFO")
    local infoSizeNames = { "Small", "Medium", "Large", "Extra Large" }
    local infoSizeIndex = 2
    for i, name in ipairs(infoSizeNames) do
        if name == Settings.infoSizeMode then infoSizeIndex = i; break end
    end
    UI.createDropdown(settingsPage, "Info Size", infoSizeNames, infoSizeIndex, function(i)
        Settings.infoSizeMode = infoSizeNames[i] or "Medium"
        Stats.saveSettings()
        UI.applyInfoSize(false)
    end)
    UI.createButton(settingsPage, "Open Info", UI.openInfoWindow)
    UI.separator(settingsPage)
    UI.sectionTitle(settingsPage, "WINDOW")
    UI.createNumber(settingsPage, "UI Size", Settings.uiSize or 10, 1, 20, function(v)
        Settings.uiSize = v
        Stats.saveSettings()
        if not State.windowFullscreen then
            UI.applyViewportFit(true)
        end
    end)
    UI.createButton(settingsPage, "Reset Window", function()
        State.windowFullscreen = false
        UI.setSidebarCollapsed(false, false)
        UI.applyViewportFit(true)
        UI.showNotification("Window Reset", "", 2)
    end)
end

local function findPath(root, ...)
    local node = root
    for _, name in ipairs({ ... }) do
        if not node then
            return nil
        end
        node = node:FindFirstChild(name)
    end
    return node
end

local function safeRequire(...)
    local module = findPath(Services.ReplicatedStorage, ...)
    if not module then
        return nil
    end
    local ok, result = pcall(require, module)
    return ok and result or nil
end

local vendorDropdownRefreshQueued = false
local offerPrice
local isPaidOffer
local isFreeOffer

-- Resolve the session-scoped EventMergeGrid id from an exact module signal/map
-- or from the LocalData owner that actually exposes the EventMergeGrid subtree.
-- A verified module id may differ from the wrapper replica id; it is never
-- hardcoded or borrowed from MergeGrid/Orders.
State.refreshEventCarrier = function(source, observedId)
    local dataReplica = Data.LocalData and Data.LocalData.DataReplica
    local replicaData = type(dataReplica) == "table" and dataReplica.Data or nil
    local eventGrid = type(replicaData) == "table" and replicaData.EventMergeGrid or nil
    local currentId = type(dataReplica) == "table" and tonumber(dataReplica.Id
        or dataReplica.ReplicaId or dataReplica.ReplicaID or dataReplica.ID) or nil
    local observed = tonumber(observedId)
    local previousId = tonumber(Data.ReplicaIDs and Data.ReplicaIDs.EventMergeGrid)
    local ownerAvailable = type(dataReplica) == "table" and type(eventGrid) == "table"
    local ownerLost = State.eventCarrierOwner ~= nil and not ownerAvailable
    local ownerIdentityChanged = ownerAvailable and (State.eventCarrierOwner ~= dataReplica
        or State.eventCarrierOwnerId ~= currentId)
    local gridChanged = ownerAvailable and State.eventCarrierGrid ~= eventGrid

    if ownerLost and not observed then
        State.eventCarrierOwner = nil
        State.eventCarrierGrid = nil
        State.eventCarrierOwnerId = nil
        if Data.ReplicaIDs then Data.ReplicaIDs.EventMergeGrid = nil end
        State.eventActionState = nil
        State.eventGridCache = nil
        return nil
    end

    local provedId = observed
    if not provedId and ownerAvailable then
        provedId = not ownerIdentityChanged and previousId or currentId
    elseif not provedId then
        provedId = previousId
    end
    if not provedId then
        if ownerIdentityChanged or gridChanged then
            State.eventCarrierOwner = nil
            State.eventCarrierGrid = nil
            State.eventCarrierOwnerId = nil
            if Data.ReplicaIDs then Data.ReplicaIDs.EventMergeGrid = nil end
            State.eventActionState = nil
            State.eventGridCache = nil
        end
        return nil
    end

    local changed = ownerIdentityChanged or gridChanged or previousId ~= provedId
    Data.ReplicaIDs = Data.ReplicaIDs or {}
    Data.ReplicaIDsSeenAt = Data.ReplicaIDsSeenAt or {}
    Data.ReplicaIDs.EventMergeGrid = provedId
    Data.ReplicaIDsSeenAt.EventMergeGrid = tick()
    State.eventCarrierOwner = ownerAvailable and dataReplica or nil
    State.eventCarrierGrid = ownerAvailable and eventGrid or nil
    State.eventCarrierOwnerId = ownerAvailable and currentId or nil
    State.eventCarrierSource = source
    if changed then
        State.eventActionState = nil
        State.eventGridCache = nil
        State.eventLastDiagFingerprint = nil
    end
    return provedId, dataReplica, changed
end

-- THE daily-slot invariant. The Daily Prizes UI is a FIXED list of 7 visible slots
-- and ClaimDailyReward only ever accepts a slot index 1..7. Absolute streak days
-- (8, 11, 14, ...) fold onto their weekly slot: Day 8 -> 1, Day 13 -> 6, Day 14 -> 7.
-- EVERY daily path must pass an index through here before storing, logging as
-- claimable, or firing the remote. Returns nil for non-numeric/invalid input.
function Daily.slot(n)
    n = tonumber(n)
    if not n or n < 1 then return nil end
    return ((math.floor(n) - 1) % 7) + 1
end

function Daily.isRemote(obj)
    if not obj then
        return false
    end
    local ok, result = pcall(function()
        return obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction")
    end)
    return ok and result or false
end

function Daily.findRemoteInFolder(folder)
    if not folder then
        return nil
    end
    local remote = folder:FindFirstChild("ClaimDailyReward")
    if Daily.isRemote(remote) then
        return remote
    end
    return nil
end

scheduleVendorDropdownRefresh = function(delaySeconds, force)
    if vendorDropdownRefreshQueued and not force then
        return
    end

    if not force then
        vendorDropdownRefreshQueued = true
    end
    local scheduledRunId = RUN_ID
    task.delay(math.max(tonumber(delaySeconds) or 0.05, 0.03), function()
        if not force then
            vendorDropdownRefreshQueued = false
        end

        if State.closed or (_G and _G.MergeShopRunId ~= scheduledRunId) then return end

        if refreshVendorDropdown then
            pcall(refreshVendorDropdown)
        end
    end)
end

local function caseValue(tbl, key)
    if type(tbl) ~= "table" then
        return nil
    end
    local exact = rawget(tbl, key)
    if exact ~= nil then
        return exact
    end
    local wanted = tostring(key):lower()
    for k, v in pairs(tbl) do
        if tostring(k):lower() == wanted then
            return v
        end
    end
    return nil
end

local function initBackend()
    if State.closed or not State.running then
        return
    end
    Data.LocalData = safeRequire("ClientModules", "LocalDataModule")
    local mc = safeRequire("Shared", "MergeItemConfig")
    if mc then
        Data.Items = mc.Items or {}
        Data.GridSize = mc.GridSize or 60
    end
    local inv = safeRequire("Shared", "InventoryItemConfig")
    if inv then
        Data.InventoryItems = inv.Items or {}
    end
    local cur = safeRequire("Shared", "CurrencyInfo")
    if cur then
        Data.CurrencyInfo = cur
    end
    Data.BuildConfig = safeRequire("Shared", "BuildableConfig")
    Data.MerchantInfo = safeRequire("Shared", "MerchantInfo")
    Data.EventMergeInfo = safeRequire("Shared", "EventMergeInfo")
    Data.ObbyInfo = safeRequire("Shared", "ObbyInfo")
    Data.RewardInfo = safeRequire("Shared", "RewardInfo")
    if not runIsCurrent() then return end
    -- Backend init only refreshes the countdown text. The 3D course itself is
    -- still cloned lazily, the first time the Misc page is actually shown.
    if UI.obbyPreviewDeferred ~= nil then
        UI.obbyPreviewDeferred = tostring(Settings.obstacleDifficulty or "Hard")
        if UI.refreshObbyCountdown then UI.refreshObbyCountdown() end
    elseif UI.updateObbyPreview then
        UI.updateObbyPreview(Settings.obstacleDifficulty)
    end

    local events = Services.ReplicatedStorage:FindFirstChild("Events")
    if events then
        Data.Events.ClaimPickup = events:FindFirstChild("ClaimPickup")
        Data.Events.SpawnPickup = events:FindFirstChild("SpawnPickup")
        Data.Events.BuildHold = events:FindFirstChild("BuildHold")
        Data.Events.ClaimDaily = Daily.findRemoteInFolder(events) or Data.Events.ClaimDaily
        Data.Events.ClaimSpin = events:FindFirstChild("ClaimSpin")
        Data.Events.StartObby = events:FindFirstChild("StartObby")
        Data.Events.BuyVendorOffer = events:FindFirstChild("BuyMerchantOffer")
            or events:FindFirstChild("BuyVendorOffer")
            or Data.Events.BuyVendorOffer
        Data.Events.BreakBubble = events:FindFirstChild("BreakBubble")
    end

    local remoteEvents = Services.ReplicatedStorage:FindFirstChild("RemoteEvents")
    Data.ReplicaSignal = remoteEvents and remoteEvents:FindFirstChild("ReplicaSignal")
    -- Some LocalData builds publish their already-known replica map. Read that
    -- exact EventMergeGrid key once; never scan or borrow another module's id.
    do
        local maps = {}
        if type(Data.LocalData) == "table" then
            for _, key in ipairs({ "ReplicaIDs", "ReplicaIds", "Replicas" }) do
                if type(Data.LocalData[key]) == "table" then maps[#maps + 1] = Data.LocalData[key] end
            end
        end
        local dataReplica = Data.LocalData and Data.LocalData.DataReplica
        if type(dataReplica) == "table" then
            for _, key in ipairs({ "ReplicaIDs", "ReplicaIds", "Replicas" }) do
                if type(dataReplica[key]) == "table" then maps[#maps + 1] = dataReplica[key] end
            end
        end
        for _, map in ipairs(maps) do
            local knownId = tonumber(map.EventMergeGrid or map.eventMergeGrid or map.eventmergegrid)
            if knownId and State.refreshEventCarrier("replica-map", knownId) then
                break
            end
        end
    end
    State.refreshEventCarrier("LocalData.DataReplica.Id+EventMergeGrid")
    -- One shared listener routes exact carrier discovery, confirmations and
    -- coalesced feature wakes without registering duplicate callbacks.
    if Data.ReplicaSignal then
        UI.trackConnection(Data.ReplicaSignal.OnClientEvent:Connect(function(id, mod, ...)
            if type(id) == "number" and type(mod) == "string" then
                local lower = mod:lower()
                if lower == "tipjar_dispensed" then
                    Data.ReplicaIDs = Data.ReplicaIDs or {}
                    Data.ReplicaIDsSeenAt = Data.ReplicaIDsSeenAt or {}
                    Data.ReplicaIDs.TipJarCarrier = id
                    Data.ReplicaIDsSeenAt.TipJarCarrier = tick()
                end
                local eventMessage = lower == "eventmergegrid" or lower == "eventgrid"
                    or lower:find("eventmerge_", 1, true) == 1
                    or lower:find("eventgrid_", 1, true) == 1
                if lower == "tipjar" or lower == "tipjarcarrier" or lower == "mergegrid"
                    or lower == "orders" or lower == "order" then
                    Data.ReplicaIDs = Data.ReplicaIDs or {}
                    Data.ReplicaIDs[mod] = id
                    if lower == "mergegrid" then
                        Data.ReplicaIDs.MergeGrid = id
                        if not Data.ReplicaID and not (Data.LocalData and Data.LocalData.DataReplica) then
                            Data.ReplicaID = id
                        end
                    elseif lower == "orders" then Data.ReplicaIDs.Orders = id
                    elseif lower == "order" then Data.ReplicaIDs.Order = id end
                end
                local eventIdChanged = false
                if eventMessage then
                    local learned, _, changed = State.refreshEventCarrier("ReplicaSignal:" .. mod, id)
                    eventIdChanged = learned ~= nil and changed == true
                end
                State.spinReplicaIds = State.spinReplicaIds or {}
                State.obbyReplicaIds = State.obbyReplicaIds or {}
                local wake
                if eventMessage and tonumber(Data.ReplicaIDs.EventMergeGrid) == id then wake = "event"
                elseif lower:find("spin", 1, true) or lower:find("wheel", 1, true) then wake = "spin"
                elseif lower:find("obb", 1, true) or lower:find("obstacle", 1, true)
                    or lower:find("course", 1, true) or lower:find("parkour", 1, true) then wake = "obby" end
                if wake == "spin" then State.spinReplicaIds[id] = true end
                if wake == "obby" then State.obbyReplicaIds[id] = true end
                -- Dedicated Spin/Obby replicas can omit their feature name on a
                -- follow-up response. Event deliberately never uses id-only routing
                -- because its carrier is shared with high-frequency player data.
                if not wake and State.spinReplicaIds[id] then wake = "spin"
                elseif not wake and State.obbyReplicaIds[id] then wake = "obby" end
                if not wake then return end

                local packed = table.pack(...)
                local function negativeSignalText(value)
                    local scalar = tostring(value or ""):lower()
                    return scalar:find("fail", 1, true) or scalar:find("reject", 1, true)
                        or scalar:find("error", 1, true) or scalar:find("denied", 1, true)
                        or scalar:find("cooldown", 1, true) or scalar:find("locked", 1, true)
                        or scalar:find("unavailable", 1, true) or scalar:find("unsuccess", 1, true)
                        or scalar:find("incomplete", 1, true) or scalar:find("notclaimed", 1, true)
                        or scalar:find("not_claimed", 1, true) or scalar:find("not claimed", 1, true)
                        or scalar:find("cancel", 1, true) or scalar:find("abort", 1, true)
                end
                local signalNegative = negativeSignalText(lower)
                local signalPositivePayload = false
                for index = 1, math.min(packed.n, 4) do
                    local value = packed[index]
                    if value == false then
                        signalNegative = true
                    elseif type(value) == "string" then
                        if negativeSignalText(value) then signalNegative = true end
                    elseif type(value) == "table" then
                        for _, key in ipairs({ "Success", "Ok", "Claimed", "Completed",
                            "Rewarded", "Running", "Started" }) do
                            local outcome = caseValue(value, key)
                            if outcome == false then
                                signalNegative = true
                            elseif outcome == true then
                                signalPositivePayload = true
                            end
                        end
                        for _, key in ipairs({ "Error", "Reason", "Status", "Message" }) do
                            local detail = caseValue(value, key)
                            if detail ~= nil and negativeSignalText(detail) then
                                signalNegative = true
                            end
                        end
                    end
                end
                if eventMessage then
                    if tonumber(Data.ReplicaIDs and Data.ReplicaIDs.EventMergeGrid) == id then
                        local compact = {}
                        for index = 1, math.min(packed.n, 4) do
                            local value = packed[index]
                            if type(value) == "string" or type(value) == "number"
                                or type(value) == "boolean" then
                                compact[#compact + 1] = tostring(value)
                            elseif type(value) == "table" then
                                for _, key in ipairs({ "Action", "Operation", "Slot", "Source", "Destination",
                                    "Success", "Ok", "Reason", "Status" }) do
                                    local detail = caseValue(value, key)
                                    if type(detail) == "string" or type(detail) == "number"
                                        or type(detail) == "boolean" then
                                        compact[#compact + 1] = tostring(key) .. "=" .. tostring(detail)
                                    end
                                end
                            end
                        end
                        State.eventServerSignalSerial = (State.eventServerSignalSerial or 0) + 1
                        State.eventLastServerSignal = {
                            serial = State.eventServerSignalSerial,
                            name = lower,
                            args = compact,
                            negative = signalNegative and true or false,
                        }
                    end
                end
                if wake == "spin" then
                    local signalPositive = not signalNegative and (signalPositivePayload
                        or lower:find("success", 1, true)
                        or lower:find("claimed", 1, true) or lower:find("complete", 1, true)
                        or lower:find("reward", 1, true) or lower:find("spun", 1, true)
                        or lower:find("finished", 1, true))
                    if signalPositive then
                        State.spinSignalEpoch = (State.spinSignalEpoch or 0) + 1
                    end
                end
                if wake == "obby" then
                    if not signalNegative and (lower:find("start", 1, true)
                        or lower:find("running", 1, true) or lower:find("began", 1, true)
                        or lower:find("spawn", 1, true)) then
                        State.obbyRunningSignalEpoch = (State.obbyRunningSignalEpoch or 0) + 1
                    end
                end
                if wake == "event" then
                    if eventIdChanged then
                        State.eventGridCache = nil
                        State.eventActionState = nil
                        State.eventLastDiagFingerprint = nil
                        if Settings.perfDiag and State.eventDiag then
                            State.eventDiag("replica-learned", "[EventGrid] replica learned id="
                                .. tostring(id), "DEBUG")
                        end
                    end
                    if State.requestEventGridWake then
                        State.requestEventGridWake(eventIdChanged and "replica-learned" or "replica-update")
                    else
                        State.eventWakePending = true
                    end
                elseif wake == "spin" and State.requestSpinWake then
                    State.requestSpinWake("replica-update")
                elseif wake == "obby" and State.requestObbyWake then
                    State.requestObbyWake("replica-update")
                end
            end
        end))
    end
    -- ReplicaClient exposes OnChange(callback), not an OnSet signal. Route the
    -- exact top-level path in O(1): replica mutations are the authoritative wake
    -- for Event Inbox/Grid, Obby, Spin and order-demand invalidation.
    do
        local dataReplica = Data.LocalData and Data.LocalData.DataReplica
        local currencyRoots = { Currencies = true, Currency = true, Wallet = true,
            Resources = true, Stats = true, ProfileStats = true }
        local function replicaMutation(_, path)
            if State.closed or not State.running then return end
            if type(path) ~= "table" then return end
            local root = path[1]
            -- Balances replicate here: refresh the live Stats (coalesced).
            if currencyRoots[root] and Stats.requestRefresh then Stats.requestRefresh("replica") end
            if root == "EventMergeGrid" then
                State.eventSnapshotCache = nil
                if Settings.mergeEvent and State.requestEventGridWake then
                    State.requestEventGridWake("replica-change")
                end
            elseif root == "ProfileStats" or root == "Tutorial" or root == "Plot" then
                -- Only the Event unlock gate reads these roots. Once the Event is
                -- known to be open, every main-grid action (ProfileStats moves on
                -- each merge) would rebuild the Event snapshot and hold the shared
                -- grid frame for nothing.
                if Settings.mergeEvent and State.eventLastFeatureState ~= true
                    and State.requestEventGridWake then
                    State.requestEventGridWake("unlock-dependency")
                end
            elseif root == "Orders" then
                if State.invalidateOrderPlan then State.invalidateOrderPlan("orders-replica") end
            elseif root == "MergeGrid" then
                -- Held counts drive per-order missing/progress. A slot mutation
                -- must invalidate the selected-order snapshot immediately.
                if State.invalidateOrderPlan then State.invalidateOrderPlan("grid-replica") end
            elseif root == "Obbies" then
                if Settings.handleObstacleCourse and State.requestObbyWake then
                    State.requestObbyWake("replica-change")
                end
            elseif root == "Rewards" then
                if (path[2] == nil or path[2] == "Daily") and Daily.requestWake then
                    Daily.requestWake("replica-change")
                end
                -- ReplicaClient may replace Rewards as a whole.  Drop the node
                -- cache even for sibling changes; wake Spin for its own branch
                -- or for a root-table replacement.
                State.spinNodeCache = nil
                if (path[2] == nil or path[2] == "Spin")
                    and Settings.spinReward and State.requestSpinWake then
                    State.requestSpinWake("replica-change")
                end
            end
        end
        local okConnect, connection = pcall(function()
            if dataReplica and type(dataReplica.OnChange) == "function" then
                return dataReplica:OnChange(replicaMutation)
            end
            return nil
        end)
        if okConnect and connection then UI.trackConnection(connection) end
    end
    -- Spin remotes can be created after LocalData initializes.  A filtered
    -- descendant listener invalidates the cached path and produces one wake.
    do
        local function spinRemoteChanged(remote, removing)
            if remote and remote.Name == "ClaimDailyReward" then
                if removing and Data.Events.ClaimDaily == remote then Data.Events.ClaimDaily = nil end
                if not removing and Daily.isRemote(remote) then
                    Daily.rememberRemote(remote)
                    Daily.requestWake("remote-added")
                end
            end
            if not remote or remote.Name ~= "ClaimSpin" then return end
            if removing and Data.Events.ClaimSpin == remote then Data.Events.ClaimSpin = nil end
            if not removing and Daily.isRemote(remote) then Data.Events.ClaimSpin = remote end
            if Settings.spinReward and State.requestSpinWake then
                State.requestSpinWake("remote-change")
            end
        end
        UI.trackConnection(Services.ReplicatedStorage.DescendantAdded:Connect(function(remote)
            spinRemoteChanged(remote, false)
        end))
        UI.trackConnection(Services.ReplicatedStorage.DescendantRemoving:Connect(function(remote)
            spinRemoteChanged(remote, true)
        end))
    end
    if Data.Events.SpawnPickup then
        UI.trackConnection(Data.Events.SpawnPickup.OnClientEvent:Connect(function(...)
            if State.closed or not Settings.collectDrops then return end
            local args = table.pack(...)
            local first = args[1]
            local id = (type(first) == "number" or type(first) == "string") and first or nil
            if State.enqueuePickup then State.enqueuePickup(id, args) end
        end))
    end
    if Data.Events.ClaimSpin and Data.Events.ClaimSpin:IsA("RemoteEvent") then
        UI.trackConnection(Data.Events.ClaimSpin.OnClientEvent:Connect(function()
            State.spinSignalEpoch = (State.spinSignalEpoch or 0) + 1
            if Settings.spinReward and State.requestSpinWake then
                State.requestSpinWake("claimspin-response")
            end
        end))
    end
    UI.trackConnection(player.CharacterRemoving:Connect(function(character)
        if State.characterCFrameOwner == "obby" or (State.obbyCompletion
            and State.obbyCompletion.character == character)
            or (State.obbyPendingStart and State.obbyPendingStart.character == character) then
            if State.cancelObbyCompletion then State.cancelObbyCompletion("character-removing") end
        elseif State.characterCFrameOwner == "pickup" then
            -- The pickup worker checks player.Character on its next frame and owns
            -- no persistent transform after the old character is removed.
            State.characterCFrameOwner = nil
        end
    end))
    UI.trackConnection(player.CharacterAdded:Connect(function()
        if State.characterCFrameOwner == "pickup" or State.characterCFrameOwner == "obby" then
            State.characterCFrameOwner = nil
        end
        if Settings.handleObstacleCourse and State.requestObbyWake then
            State.requestObbyWake("character-added")
        end
    end))
    UI.log("Backend linked")
end

local function verifyBackend()
    if State.closed or not State.running or (_G and _G.MergeShopRunId ~= RUN_ID) then
        return false, "run-not-current"
    end
    if not (Data.LocalData and Data.LocalData.DataReplica and Data.LocalData.DataReplica.Data) then
        return false, "LocalData.DataReplica unavailable"
    end
    return true
end

local function gameData()
    return Data.LocalData and Data.LocalData.DataReplica and Data.LocalData.DataReplica.Data or nil
end

local function gridData()
    local d = gameData()
    return d and d.MergeGrid or nil
end

local function getOrders()
    local d = gameData()
    return d and d.Orders or {}
end

local function itemName(itemId)
    local def = Data.Items[itemId] or Data.InventoryItems[itemId] or Data.CurrencyInfo[itemId]
    return (def and (def.Name or def.DisplayName)) or tostring(itemId)
end

local function normalizeImage(value)
    if value == nil or value == "" then
        return nil
    end
    if type(value) == "number" then
        return "rbxassetid://" .. tostring(value)
    end
    value = tostring(value)
    if value:match("^%d+$") then
        return "rbxassetid://" .. value
    end
    return value
end

local function itemIcon(itemId)
    local def = Data.Items[itemId] or Data.InventoryItems[itemId] or Data.CurrencyInfo[itemId]
    if type(def) ~= "table" then
        return nil
    end
    return normalizeImage(def.DecalId or def.Icon or def.Image or def.ImageId or def.Thumbnail or def.Texture)
end

local getFeatureUiCache

local function offerQuantity(offer)
    if type(offer) ~= "table" then
        return nil
    end
    local direct = tonumber(offer.Quantity or offer.quantity)
    if direct and direct > 0 then
        return math.floor(direct)
    end
    local candidates = {}
    local weakDefaultOne = false

    local function push(value, weak)
        local n
        if type(value) == "table" then
            n = tonumber(
                value.Quantity or value.quantity or value.Qty or value.qty or value.Count or value.count or value.Amount or value.amount
            )
        else
            n = tonumber(value)
        end
        if not n or n <= 0 then
            return
        end
        if weak and n == 1 then
            weakDefaultOne = true
            return
        end
        candidates[#candidates + 1] = n
    end

    for _, key in ipairs({
        "Qty",
        "qty",
        "Count",
        "count",
        "ItemQuantity",
        "itemQuantity",
        "RewardQuantity",
        "rewardQuantity",
        "ProductQuantity",
        "productQuantity",
        "Stack",
        "stack",
    }) do
        push(offer[key], false)
    end
    push(offer.Quantity, true)
    push(offer.quantity, true)

    for _, bucketName in ipairs({ "Reward", "reward", "Item", "item", "Product", "product" }) do
        local bucket = offer[bucketName]
        if type(bucket) == "table" then
            for _, key in ipairs({ "Quantity", "quantity", "Qty", "qty", "Count", "count", "Amount", "amount" }) do
                push(bucket[key], false)
            end
        end
    end
    for _, bucketName in ipairs({ "Rewards", "rewards", "Items", "items", "Products", "products" }) do
        local bucket = offer[bucketName]
        if type(bucket) == "table" then
            for _, entry in pairs(bucket) do
                if type(entry) == "table" then
                    push(offerQuantity(entry), false)
                elseif type(entry) == "number" then
                    push(entry, false)
                end
            end
        end
    end
    local best
    for _, n in ipairs(candidates) do
        if not best or n > best then
            best = n
        end
    end
    if best then
        return best
    end
    if #candidates > 0 then
        return candidates[1]
    end
    if weakDefaultOne then
        return nil
    end
    return nil
end

local VENDOR_PENDING_CONSUMED_TTL = 4

safeCall = function(tag, fn)
    local ok, err = pcall(fn)
    if not ok then
        -- Important loop errors land in the console. Capped per session; identical
        -- consecutive errors are additionally collapsed by UI.log itself.
        if UI and UI.log and (State.safeCallLogCount or 0) < 12 then
            State.safeCallLogCount = (State.safeCallLogCount or 0) + 1
            UI.log("[" .. tostring(tag) .. "] " .. tostring(err), "Error", "ERROR")
        end
    end
    return ok
end

local function vendorPurchasedCount(section, merchant, mi, idx)
    if not (section and merchant and mi and idx) then
        return 0
    end

    local info = mi.Sections and mi.Sections[section]
    local purchased = (info and info.PurchasedKey and merchant[info.PurchasedKey]) or {}

    return tonumber(purchased[tostring(idx)]) or 0
end

local function setVendorLocalConsumed(key, value)
    if not key then
        return 0
    end

    State.vendorLocalConsumed = State.vendorLocalConsumed or {}
    State.vendorLocalConsumedAt = State.vendorLocalConsumedAt or {}

    local consumed = math.max(0, tonumber(value) or 0)

    if consumed > 0 then
        State.vendorLocalConsumed[key] = consumed
        State.vendorLocalConsumedAt[key] = tick()
    else
        State.vendorLocalConsumed[key] = nil
        State.vendorLocalConsumedAt[key] = nil
    end

    return consumed
end

local function addVendorLocalConsumed(key, amount)
    local current = key and tonumber(State.vendorLocalConsumed and State.vendorLocalConsumed[key]) or 0
    return setVendorLocalConsumed(key, current + math.max(1, tonumber(amount) or 1))
end

local function reconcileVendorLocalConsumed(key, serverBought)
    if not key then
        return 0
    end

    State.vendorServerBought = State.vendorServerBought or {}

    local bought = tonumber(serverBought) or 0
    local consumed = tonumber(State.vendorLocalConsumed and State.vendorLocalConsumed[key]) or 0
    local lastBought = tonumber(State.vendorServerBought[key])

    if lastBought == nil then
        State.vendorServerBought[key] = bought
        if consumed > 0 and bought > 0 then
            consumed = setVendorLocalConsumed(key, 0)
        end
    elseif bought > lastBought then
        consumed = math.max(0, consumed - (bought - lastBought))
        State.vendorServerBought[key] = bought
        setVendorLocalConsumed(key, consumed)
    elseif bought < lastBought then
        State.vendorServerBought[key] = bought
        consumed = setVendorLocalConsumed(key, 0)
    end

    local consumedAt = State.vendorLocalConsumedAt and State.vendorLocalConsumedAt[key]

    if consumed > 0 and consumedAt and tick() - consumedAt > VENDOR_PENDING_CONSUMED_TTL then
        consumed = setVendorLocalConsumed(key, 0)
    end

    return consumed
end

vendorMerchantSignature = function()
    local data = gameData()
    local merchant = data and data.Merchant
    if type(merchant) ~= "table" then
        return nil
    end
    local mi = Data.MerchantInfo
    local parts = {}
    for _, section in ipairs({ "Daily", "Flash" }) do
        parts[#parts + 1] = section
        parts[#parts + 1] = tostring(merchant[section .. "Start"] or merchant[section .. "start"] or "")
        local info = mi and mi.Sections and mi.Sections[section]
        local purchased = info and info.PurchasedKey and merchant[info.PurchasedKey]
        if type(purchased) == "table" then
            local keys = {}
            for k in pairs(purchased) do
                keys[#keys + 1] = tostring(k)
            end
            table.sort(keys)
            for _, k in ipairs(keys) do
                parts[#parts + 1] = k .. "=" .. tostring(purchased[k])
            end
        end
    end
    return table.concat(parts, "|")
end

refreshVendorDropdown = function()
    if State.closed or not UI.screen or not UI.screen.Parent or not UI.vendorDropdown then
        return
    end
    if State.dragActive then
        UI.vendorDropdownDirty = true
        return
    end
    UI.vendorDropdownDirty = false
    State.vendorLocalConsumed = State.vendorLocalConsumed or {}
    local options = {}
    local optionMeta = {}
    State.vendorOfferKeys = {}
    State.vendorOfferKeysByKey = {}
    local seenOfferKeys = {}
    local seenLabels = {}
    local validOfferKeys = {}
    local data = gameData()
    local merchant = data and data.Merchant
    local mi = Data.MerchantInfo

    if mi and merchant and mi.BuildOffers then
        local function windowKey(section)
            return tostring(merchant[section .. "Start"] or merchant[section .. "start"] or merchant.Start or merchant.start or "unknown")
        end
        local function remainingFor(section, offer)
            local idx = offer.Index or offer.index
            if not idx then
                return 0, 0
            end
            local bought = vendorPurchasedCount(section, merchant, mi, idx)
            if mi.GetRemainingStock then
                local ok, rem = pcall(function()
                    return mi.GetRemainingStock(offer, bought)
                end)
                if ok and tonumber(rem) then
                    return tonumber(rem), bought
                end
            end
            return math.max(0, tonumber(offer.Stock or offer.stock or 1) - bought), bought
        end
        for _, section in ipairs({ "Daily", "Flash" }) do
            local ok, offers = pcall(function()
                return mi.BuildOffers(section, merchant[section .. "Start"])
            end)
            if ok and type(offers) == "table" then
                for _, offer in ipairs(offers) do
                    local idx = offer.Index or offer.index
                    local key = idx and (tostring(section) .. ":" .. tostring(idx) .. ":" .. windowKey(section)) or nil
                    -- FIX: merchant local stock cache subtract locally consumed
                    local rawRemaining, serverBought = 0, 0
                    if idx then
                        rawRemaining, serverBought = remainingFor(section, offer)
                    end
                    local localConsumed = key and reconcileVendorLocalConsumed(key, serverBought) or 0
                    local remaining = math.max(0, rawRemaining - localConsumed)
                    local offerIsPaid = isPaidOffer(offer)

                    -- Build dropdown from every merchant offer that has remaining stock
                    -- Only hide an offer if it is clearly Robux/GamePass/DeveloperProduct paid
                    if idx and key and remaining > 0 and not seenOfferKeys[key] then
                        seenOfferKeys[key] = true

                        -- Daily offers must always be visible
                        -- Flash offers must be visible if they have remaining stock
                        -- Only hide if clearly paid (Robux/GamePass/DevProduct with Robux price)
                        if offerIsPaid then
                            validOfferKeys[key] = true
                            if Settings.vendorQuantities and Settings.vendorQuantities[key] then
                                Settings.vendorQuantities[key] = nil
                            end
                        else
                            validOfferKeys[key] = true
                            local offerId = offer.Id or offer.id
                            local name = itemName(offerId)
                            local qty = offerQuantity(offer)
                            local bundleQty = math.max(1, tonumber(qty) or 1)
                            local totalQty = remaining * bundleQty
                            -- Static offer label only: proper multiplication
                            -- sign, one single quantity, never "x 1" or "x x1".
                            -- The value sent to the backend is untouched.
                            local baseLabel = name .. "  \u{00D7}" .. tostring(totalQty)
                            local label = baseLabel
                            if seenLabels[label] then
                                label = baseLabel .. " [" .. tostring(section) .. ":" .. tostring(idx) .. "]"
                            end
                            seenLabels[label] = true
                            local maxUnits = remaining * bundleQty
                            options[#options + 1] = label
                            State.vendorOfferKeys[label] = {
                                section = section,
                                idx = idx,
                                key = key,
                                quantity = qty,
                                bundleQuantity = bundleQty,
                                remaining = remaining,
                                maxUnits = maxUnits,
                            }
                            State.vendorOfferKeysByKey[key] = State.vendorOfferKeys[label]
                            optionMeta[label] = {
                                key = key,
                                max = maxUnits,
                                remaining = remaining,
                                icon = itemIcon(offerId),
                                quantityInput = section ~= "Daily",
                            }
                        end
                    end
                end
            end
        end
    end

    if #options == 0 then
        options = { "No items" }
    end
    if type(Settings.vendorQuantities) == "table" then
        for _, key in ipairs(State.keySnapshot(Settings.vendorQuantities)) do
            if not validOfferKeys[key] then
                Settings.vendorQuantities[key] = nil
                if Settings.vendorSelectedItemKey == key then
                    Settings.vendorSelectedItemKey = nil
                    Settings.vendorSelectedItem = nil
                end
            end
        end
    end
    UI.vendorDropdown.quantityInputs = true
    UI.vendorDropdown.optionMeta = optionMeta
    local selectedIndex = indexOf(options, tostring(Settings.vendorSelectedItem or ""))
    local foundSelectedItem = false
    if selectedIndex == 1 and options[1] ~= tostring(Settings.vendorSelectedItem or "") and Settings.vendorSelectedItemKey then
        for i, opt in ipairs(options) do
            local meta = optionMeta[opt]
            if meta and meta.key == Settings.vendorSelectedItemKey then
                selectedIndex = i
                foundSelectedItem = true
                break
            end
        end
    else
        foundSelectedItem = options[selectedIndex] == tostring(Settings.vendorSelectedItem or "")
    end
    -- FIX: reset selection if item no longer in dropdown
    if Settings.vendorSelectedItemKey and not foundSelectedItem then
        Settings.vendorSelectedItemKey = nil
        Settings.vendorSelectedItem = nil
        selectedIndex = 1
    end
    if UI.vendorDropdown and type(UI.vendorDropdown.update) == "function" then
        UI.vendorDropdown.update(options, selectedIndex)
    end
end

local function normNumber(v)
    if type(v) == "number" then
        return v
    end
    if type(v) == "string" then
        return tonumber((v:gsub("[,%s]", "")))
    end
    if typeof and typeof(v) == "Instance" then
        local ok, value = pcall(function()
            return v.Value
        end)
        if ok then
            return normNumber(value)
        end
    end
    return nil
end

local nestedNumber

local function getCurrency(name)
    local d = gameData()
    if not d then
        return 0
    end
    for _, key in ipairs({ "Currencies", "Currency", "Wallet", "Resources", "Stats" }) do
        local bucket = d[key]
        local n = normNumber(caseValue(bucket, name))
        if n ~= nil then
            return n
        end
    end
    return 0
end

local function leaderStat(...)
    if not player then
        return nil
    end
    local ls = player:FindFirstChild("leaderstats")
    if not ls then
        return nil
    end
    for _, name in ipairs({ ... }) do
        local direct = ls:FindFirstChild(name)
        local n = direct and normNumber(direct)
        if n ~= nil then
            return n
        end
        local wanted = tostring(name):lower()
        for _, child in ipairs(ls:GetChildren()) do
            if child.Name:lower() == wanted then
                n = normNumber(child)
                if n ~= nil then
                    return n
                end
            end
        end
    end
    return nil
end

-- Coins value, leaderstats first then gameData buckets; nil when truly unknown
-- (so a buckets-only 0 / read-miss doesn't falsely block building).
local function coinsKnownValue()
    local ls = leaderStat("Coins", "coins", "Gold")
    if ls ~= nil then return ls end
    local d = gameData()
    if type(d) ~= "table" then return nil end
    for _, key in ipairs({ "Currencies", "Currency", "Wallet", "Resources", "Stats" }) do
        local bucket = d[key]
        for _, alias in ipairs({ "Coins", "coins", "Gold" }) do
            local n = normNumber(caseValue(bucket, alias))
            if n ~= nil then return n end
        end
    end
    return nil
end

function nestedNumber(root, names, depth, seen)
    if type(root) ~= "table" or (depth or 0) > 5 then
        return nil
    end
    seen = seen or {}
    if seen[root] then
        return nil
    end
    seen[root] = true

    for _, name in ipairs(names) do
        local direct = normNumber(caseValue(root, name))
        if direct ~= nil then
            return direct
        end
    end

    for _, value in pairs(root) do
        if type(value) == "table" then
            local found = nestedNumber(value, names, (depth or 0) + 1, seen)
            if found ~= nil then
                return found
            end
        end
    end

    return nil
end

local function canFire(key, interval)
    local now = os.clock()
    if now < (Limiter.nextAt[key] or 0) then
        return false
    end
    Limiter.nextAt[key] = now + (interval or 0.15)
    return true
end

local function isOrdersModule(module)
    module = tostring(module or "")
    return module == "Orders" or module == "Order"
end

local function getReplicaIdForModule(module)
    module = tostring(module or "")
    Data.ReplicaIDs = Data.ReplicaIDs or {}

    if isOrdersModule(module) then
        local ordersId = tonumber(Data.ReplicaIDs.Orders)
        if ordersId then
            return ordersId
        end

        local orderId = tonumber(Data.ReplicaIDs.Order)
        if orderId then
            return orderId
        end

        return nil
    end

    local exact = tonumber(Data.ReplicaIDs[module])
    if exact then
        return exact
    end

    if module == "MergeGrid" then
        return tonumber(Data.ReplicaID)
    end

    return nil
end

local function remoteCall(module, action, arg1, arg2, suffix)
    local interval = REMOTE_INTERVALS[module .. "." .. action] or 0.15
    local key = module .. "." .. action .. ":" .. tostring(suffix or arg1 or "")

    if isOrdersModule(module) then
        local replicaId = getReplicaIdForModule(module)

        if replicaId and Data.ReplicaSignal then
            if not canFire(key, interval) then
                return false
            end

            local args = { replicaId, module, action }

            if arg1 ~= nil then
                args[#args + 1] = tonumber(arg1) or arg1
            end

            if arg2 ~= nil then
                args[#args + 1] = tonumber(arg2) or arg2
            end

            State.perfRemote(module)
            return pcall(function()
                Data.ReplicaSignal:FireServer(unpackArgs(args))
            end)
        end

        if Data.LocalData and Data.LocalData.DataReplica then
            if not canFire(key .. ":DataReplica", interval) then
                return false
            end

            State.perfRemote(module)
            return pcall(function()
                Data.LocalData.DataReplica:FireServer(module, action, arg1, arg2)
            end)
        end

        return false
    end

    if not canFire(key, interval) then
        return false
    end

    if Data.LocalData and Data.LocalData.DataReplica then
        State.perfRemote(module)
        return pcall(function()
            Data.LocalData.DataReplica:FireServer(module, action, arg1, arg2)
        end)
    end

    local replicaId = getReplicaIdForModule(module)

    if Data.ReplicaSignal and replicaId then
        local args = { replicaId, module, action }

        if arg1 ~= nil then
            args[#args + 1] = tostring(arg1)
        end

        if arg2 ~= nil then
            args[#args + 1] = tostring(arg2)
        end

        State.perfRemote(module)
        return pcall(function()
            Data.ReplicaSignal:FireServer(unpackArgs(args))
        end)
    end

    return false
end

local function resolveReplicaID(module)
    if isOrdersModule(module) then
        return getReplicaIdForModule(module)
    end

    local moduleReplicaId = getReplicaIdForModule(module)
    if moduleReplicaId then
        return moduleReplicaId
    end

    local replica = Data.LocalData and Data.LocalData.DataReplica
    if replica then
        for _, key in ipairs({ "ReplicaID", "ReplicaId", "Id", "ID", "_id" }) do
            local ok, value = pcall(function()
                return replica[key]
            end)

            if ok and tonumber(value) then
                Data.ReplicaID = tonumber(value)
                return Data.ReplicaID
            end
        end
    end

    if isOrdersModule(module) then
        return nil
    end

    -- No dynamic replica id known: return nil so callers fire nothing instead of
    -- guessing a hardcoded id.
    return nil
end

local function fireReplica(module, action, arg1, arg2, key, interval)
    if not Data.ReplicaSignal then
        return false
    end

    local replicaId = resolveReplicaID(module)

    if isOrdersModule(module) and not replicaId then
        return false
    end

    if not replicaId then
        return false
    end

    if not canFire(key or (module .. "." .. action .. ":" .. tostring(arg1 or "")), interval or 0.15) then
        return false
    end

    local args = { replicaId, module, action }

    if arg1 ~= nil then
        if isOrdersModule(module) then
            args[#args + 1] = tonumber(arg1) or arg1
        else
            args[#args + 1] = tostring(arg1)
        end
    end

    if arg2 ~= nil then
        if isOrdersModule(module) then
            args[#args + 1] = tonumber(arg2) or arg2
        else
            args[#args + 1] = tostring(arg2)
        end
    end

    State.perfRemote(module)
    return pcall(function()
        Data.ReplicaSignal:FireServer(unpackArgs(args))
    end)
end

local function fireEvent(event, key, interval, ...)
    if not event then
        return false
    end

    if key and not canFire(key, interval or 0.15) then
        return false
    end

    local args, count = { ... }, select("#", ...)
    State.perfRemote("Event." .. tostring(event.Name or key or "unknown"))
    return pcall(function()
        if event:IsA("RemoteFunction") then
            return event:InvokeServer(unpackArgs(args, 1, count))
        end
        event:FireServer(unpackArgs(args, 1, count))
    end)
end

-- Resolve the dynamic TipJar replica id from the safest available source.
-- Checks only exact safe keys: Data.ReplicaIDs.TipJarCarrier (identifier),
-- Data.ReplicaIDs["TipJarCarrier"] (string), Data.ReplicaIDs["TipJar"] (string),
-- and any key whose lowercase is exactly "tipjar" or "tipjarcarrier".
-- NEVER uses Data.ReplicaID, MergeGrid id, hardcoded values, or broad-tip keys.
-- The resolved id is TRANSPORT ONLY; it never proves TipJar unlock.
local function resolveTipJarReplicaId()
    if not Data.ReplicaIDs then return nil end
    local direct = tonumber(Data.ReplicaIDs.TipJarCarrier)
    if direct and direct > 0 then return direct end
    for _, key in ipairs({ "TipJarCarrier", "TipJar" }) do
        local id = tonumber(Data.ReplicaIDs[key])
        if id and id > 0 then return id end
    end
    for k, v in pairs(Data.ReplicaIDs) do
        local lower = tostring(k):lower()
        if (lower == "tipjar" or lower == "tipjarcarrier") and type(v) == "number" and v > 0 then
            return v
        end
    end
    return nil
end

-- ===== Auto Tip Jar: state-based fill detection (no timer/cooldown probe) =====
-- Source of truth is the jar's observed fill. Both evidence sources REQUIRE an
-- explicit TipJar/Jar context, so random Rewards counts, tutorial tips, or stray
-- "24/24" text can never be mistaken for the jar.
local TIPJAR_CURRENT_KEYS = { "Amount", "Current", "Stored", "Value", "Count", "Tips" }
local TIPJAR_CAPACITY_KEYS = { "Capacity", "Max", "MaxTips" }

local function tipJarJarContext(name)
    return tostring(name or ""):lower():find("jar", 1, true) ~= nil
end

-- Reads a fill pair from a table's OWN fields (Amount/Capacity, Current/Max,
-- Stored/MaxTips, Value/Max, Count/Max, Tips/MaxTips). Caller guarantees the table
-- is already inside a TipJar/Jar context.
local function tipJarFillPair(tbl)
    if type(tbl) ~= "table" then return nil end
    local current
    for _, k in ipairs(TIPJAR_CURRENT_KEYS) do
        local n = tonumber(caseValue(tbl, k))
        if n then current = n break end
    end
    if current == nil then return nil end
    local capacity
    for _, k in ipairs(TIPJAR_CAPACITY_KEYS) do
        local n = tonumber(caseValue(tbl, k))
        if n then capacity = n break end
    end
    if capacity and capacity > 0 then
        return current, capacity
    end
    return nil
end

-- Replicated player-data fill. Recurses gameData(); once inside a TipJar/Jar-named
-- key it checks the CURRENT table's own fields (so TipJar = { Amount, Capacity } is
-- detected), not only child tables. Never reads a fill pair outside Jar context.
local function scanTipJarData()
    local d = gameData()
    if type(d) ~= "table" then return nil end
    local seen = {}
    local function scan(tbl, path, inJar, depth)
        if type(tbl) ~= "table" or seen[tbl] or depth > 6 then return nil end
        seen[tbl] = true
        if inJar then
            local cur, cap = tipJarFillPair(tbl)
            if cur then
                return cur, cap, "data:" .. (path ~= "" and path or "TipJar")
            end
        end
        for k, v in pairs(tbl) do
            if type(v) == "table" then
                local key = tostring(k)
                local childPath = path == "" and key or (path .. "." .. key)
                local cur, cap, src = scan(v, childPath, inJar or tipJarJarContext(key), depth + 1)
                if cur then return cur, cap, src end
            end
        end
        return nil
    end
    return scan(d, "", false, 0)
end

-- "<current>/<capacity>" parsed from UI text.
local function tipJarTextFill(text)
    local cur, cap = tostring(text or ""):match("(%d+)%s*/%s*(%d+)")
    if cur and cap then
        local c, m = tonumber(cur), tonumber(cap)
        if c and m and m > 0 then return c, m end
    end
    return nil
end

-- Cached Tip Jar references. The native path is stable in Merge Shop; a bounded
-- incremental fallback handles renamed containers without walking all PlayerGui
-- descendants in one frame.
local tipJarLabelCache = nil
local tipJarRootCache = nil
local tipJarDiscoveryStack = nil

local function tipJarReadLabel(inst)
    if not inst then return nil end
    local ok, alive = pcall(function()
        return inst.Parent ~= nil and (inst:IsA("TextLabel") or inst:IsA("TextBox") or inst:IsA("TextButton"))
    end)
    if not ok or not alive then return nil end
    local okText, text = pcall(function() return inst.Text end)
    if not okText then return nil end
    return tipJarTextFill(text)
end

local function tipJarRootValid(root)
    if not (root and root.Parent and PlayerGui) then return false end
    local ok, valid = pcall(function() return root:IsDescendantOf(PlayerGui) end)
    return ok and valid
end

local function findTipJarRoot()
    if tipJarRootValid(tipJarRootCache) then return tipJarRootCache end
    tipJarRootCache = nil
    tipJarLabelCache = nil

    local mergeGui = PlayerGui and PlayerGui:FindFirstChild("MergeGui")
    local topBar = mergeGui and mergeGui:FindFirstChild("TopBar")
    local orders = topBar and topBar:FindFirstChild("Orders")
    local direct = orders and orders:FindFirstChild("TipJar")
    if direct then
        tipJarRootCache = direct
        tipJarDiscoveryStack = nil
        return direct
    end

    if not tipJarDiscoveryStack then
        tipJarDiscoveryStack = PlayerGui and { PlayerGui } or {}
    end
    local visited = 0
    while #tipJarDiscoveryStack > 0 and visited < 32 do
        local inst = table.remove(tipJarDiscoveryStack)
        visited = visited + 1
        if inst and inst.Parent then
            local name = inst.Name
            if name ~= GUI_NAME and name ~= LEGACY_GUI_NAME then
                if tipJarJarContext(name) then
                    tipJarRootCache = inst
                    tipJarDiscoveryStack = nil
                    return inst
                end
                local ok, children = pcall(function() return inst:GetChildren() end)
                if ok and children then
                    for i = #children, 1, -1 do
                        tipJarDiscoveryStack[#tipJarDiscoveryStack + 1] = children[i]
                    end
                end
            end
        end
    end
    if #tipJarDiscoveryStack == 0 then tipJarDiscoveryStack = nil end
    return nil
end

-- PlayerGui fill. Reuses a live label, then searches only the cached Tip Jar
-- container. Discovery outside that container is cooperatively bounded above.
local function scanTipJarGui()
    if not PlayerGui then return nil end
    local c, m = tipJarReadLabel(tipJarLabelCache)
    if c then return c, m, "ui:" .. tostring(tipJarLabelCache.Name) end
    if tipJarLabelCache and not tipJarLabelCache.Parent then tipJarLabelCache = nil end

    local root = findTipJarRoot()
    if not root then return nil end
    local stack, visited = { root }, 0
    while #stack > 0 and visited < 96 do
        local inst = table.remove(stack)
        visited = visited + 1
        if inst:IsA("TextLabel") or inst:IsA("TextBox") or inst:IsA("TextButton") then
            local cc, mm = tipJarReadLabel(inst)
            if cc then
                tipJarLabelCache = inst
                return cc, mm, "ui:" .. tostring(inst.Name)
            end
        end
        local ok, children = pcall(function() return inst:GetChildren() end)
        if ok and children then
            for i = #children, 1, -1 do stack[#stack + 1] = children[i] end
        end
    end
    return nil
end

-- Current fill state: returns current, capacity, source (all nil when unreadable).
-- The stable cached UI label is cheapest; replicated data remains the fallback.
local function getTipJarFillState()
    local cur, cap, src = scanTipJarGui()
    if cur and cap then return cur, cap, src end
    cur, cap, src = scanTipJarData()
    if cur and cap then return cur, cap, src end
    return nil
end

-- On-change + hard-capped diagnostics (no feed spam, never fire a remote).
local function tipJarFillDiag(current, capacity, source)
    if (State.tipJarFillDiagCount or 0) >= 5 then return end
    local full = type(current) == "number" and type(capacity) == "number"
        and capacity > 0 and current >= capacity
    local desc = string.format("[TipJarFill] current=%s capacity=%s full=%s source=%s",
        tostring(current), tostring(capacity), tostring(full), tostring(source))
    if desc ~= State.tipJarFillDiagLast then
        State.tipJarFillDiagLast = desc
        State.tipJarFillDiagCount = (State.tipJarFillDiagCount or 0) + 1
        UI.log(desc)
    end
end

local function tipJarFireDiag(path, ok, sig)
    if (State.tipJarFireDiagCount or 0) >= 10 then return end
    local desc = string.format("[TipJarFire] path=%s ok=%s sig=%s",
        tostring(path), tostring(ok), tostring(sig))
    if desc ~= State.tipJarFireDiagLast then
        State.tipJarFireDiagLast = desc
        State.tipJarFireDiagCount = (State.tipJarFireDiagCount or 0) + 1
        UI.log(desc)
    end
end

-- Auto Tip Jar trigger -- STATE-BASED. Fires exactly once on each rising edge to a
-- full jar and re-arms when it drops below full. No timer probe, no cooldown guess.
local function triggerTipJar()
    if not Settings.autoTipJar then
        return false
    end

    local current, capacity, source = getTipJarFillState()
    tipJarFillDiag(current, capacity, source)

    local full = type(current) == "number" and type(capacity) == "number"
        and capacity > 0 and current >= capacity
    if not full then
        -- Re-arm ONLY on a POSITIVE not-full reading. An unreadable state
        -- (current == nil: panel closed, label cache lost, throttled walk) must
        -- keep the last full-edge latch -- resetting on nil made the edge
        -- re-fire the same fill every time readability flapped.
        if current ~= nil then
            State.tipJarWasFull = false
            State.tipJarFullSig = nil
        end
        return false
    end

    local sig = tostring(source) .. ":" .. tostring(current) .. "/" .. tostring(capacity)
    if State.tipJarWasFull then
        return false
    end

    State.tipJarWasFull = true
    State.tipJarFullSig = sig

    -- Fire once. Prefer ReplicaSignal with a real resolved id; otherwise fall back to
    -- the known-working DataReplica path. Never Data.ReplicaID / MergeGrid / hardcoded.
    local replicaId = resolveTipJarReplicaId()
    local path, ok = "none", false
    if Data.ReplicaSignal and type(replicaId) == "number" and replicaId > 0 then
        path = "ReplicaSignal:" .. tostring(replicaId)
        ok = pcall(function()
            Data.ReplicaSignal:FireServer(replicaId, "TipJar", "Trigger")
        end)
    elseif Data.LocalData and Data.LocalData.DataReplica then
        path = "DataReplica"
        ok = pcall(function()
            Data.LocalData.DataReplica:FireServer("TipJar", "Trigger")
        end)
    end

    if ok then
        UI.bumpActionCounter("tipjar", 1)
        UI.log("[TipJar] triggered (jar full)", "TipJar")
    end
    tipJarFireDiag(path, ok, sig)
    return ok
end

local function getRoot()
    local char = player and player.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function pickupIdFromObject(obj)
    if not obj then
        return nil
    end
    for _, key in ipairs({ "id", "Id", "ID", "pickupId", "PickupId", "PickupID" }) do
        local ok, value = pcall(function()
            return obj:GetAttribute(key)
        end)
        if ok and value ~= nil then
            return tostring(value)
        end
    end
    -- Targeted ValueBase probe (IntValue/StringValue/NumberValue named like an
    -- id): direct FindFirstChild only, never a descendant scan.
    for _, key in ipairs({ "Id", "ID", "PickupId", "PickupID" }) do
        local child = obj:FindFirstChild(key)
        if child then
            local ok, value = pcall(function()
                return child:IsA("ValueBase") and child.Value or nil
            end)
            if ok and (type(value) == "number" or (type(value) == "string" and value ~= "")) then
                return tostring(value)
            end
        end
    end
    if obj.Name:match("^%d+$") then
        return obj.Name
    end
    if obj.Parent and obj.Parent.Name:match("^%d+$") then
        return obj.Parent.Name
    end
    return nil
end

local PICKUP_FOLDERS = { "Pickups", "EnergyPickups", "CurrencyPickups", "DropPickups", "Drops" }
local PICKUP_BATCH_LIMIT = 10
local PICKUP_QUEUE_CAP = 200
local PICKUP_REMOTE_CONFIRM_DELAY = 0.12
local PICKUP_DEFERRED_CAP = 64
local PICKUP_MAX_ATTEMPTS = 3
local PICKUP_ENTRY_TTL = 30
local cachedPickupFolders = setmetatable({}, { __mode = "k" })

local function pickupPartFromObject(obj)
    if typeof(obj) ~= "Instance" then return nil end
    if obj:IsA("BasePart") then return obj end
    if obj:IsA("Model") then return obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart") end
    return obj:FindFirstChildWhichIsA("BasePart")
end

State.pickupEvidenceFromPayload = function(payload, hintedId)
    local evidence = { id = hintedId ~= nil and tostring(hintedId) or nil }
    local function accept(value, depth)
        if value == nil or depth > 2 then return end
        local valueType = typeof(value)
        if valueType == "Instance" then
            evidence.instance = evidence.instance or value
            local part = pickupPartFromObject(value)
            if part then
                evidence.position = evidence.position or part.Position
                evidence.cframe = evidence.cframe or part.CFrame
            end
            return
        elseif valueType == "Vector3" then
            evidence.position = evidence.position or value
            return
        elseif valueType == "CFrame" then
            evidence.cframe = evidence.cframe or value
            evidence.position = evidence.position or value.Position
            return
        end
        if type(value) ~= "table" then
            if depth == 0 and evidence.id == nil
                and (type(value) == "number" or type(value) == "string") then
                local text = tostring(value)
                if text ~= "" then evidence.id = text end
            end
            return
        end

        for _, key in ipairs({ "id", "Id", "ID", "pickupId", "PickupId", "PickupID" }) do
            local id = value[key]
            if evidence.id == nil and (type(id) == "number" or type(id) == "string")
                and tostring(id) ~= "" then evidence.id = tostring(id) end
        end
        for _, key in ipairs({ "Instance", "instance", "Object", "object", "Model", "model",
            "Part", "part", "Pickup", "pickup" }) do
            local object = value[key]
            if typeof(object) == "Instance" then evidence.instance = evidence.instance or object end
        end
        for _, key in ipairs({ "CFrame", "cframe" }) do
            local cf = value[key]
            if typeof(cf) == "CFrame" then
                evidence.cframe = evidence.cframe or cf
                evidence.position = evidence.position or cf.Position
            end
        end
        for _, key in ipairs({ "Position", "position", "Pos", "pos" }) do
            local pos = value[key]
            if typeof(pos) == "Vector3" then evidence.position = evidence.position or pos
            elseif typeof(pos) == "CFrame" then
                evidence.cframe = evidence.cframe or pos
                evidence.position = evidence.position or pos.Position
            elseif type(pos) == "table" then
                local x = tonumber(pos.X or pos.x or pos[1])
                local y = tonumber(pos.Y or pos.y or pos[2])
                local z = tonumber(pos.Z or pos.z or pos[3])
                if x and y and z then evidence.position = evidence.position or Vector3.new(x, y, z) end
            end
        end
        if not evidence.position then
            local x = tonumber(value.X or value.x)
            local y = tonumber(value.Y or value.y)
            local z = tonumber(value.Z or value.z)
            if x and y and z then evidence.position = Vector3.new(x, y, z) end
        end
        for _, key in ipairs({ "PickupType", "pickupType", "Type", "type", "Kind", "kind" }) do
            local pickupType = value[key]
            if evidence.pickupType == nil and (type(pickupType) == "string" or type(pickupType) == "number") then
                evidence.pickupType = tostring(pickupType)
            end
        end
        for _, key in ipairs({ "Amount", "amount", "Quantity", "quantity", "Count", "count" }) do
            local amount = tonumber(value[key])
            if evidence.amount == nil and amount then evidence.amount = amount end
        end
        for _, key in ipairs({ "Payload", "payload", "Data", "data", "Pickup", "pickup" }) do
            local nested = value[key]
            if type(nested) == "table" and nested ~= value then accept(nested, depth + 1) end
        end
        local arrayCount = tonumber(rawget(value, "n")) or #value
        for i = 1, math.min(arrayCount, 6) do accept(value[i], depth + 1) end
    end
    accept(payload, 0)
    if evidence.id == "" then evidence.id = nil end
    if not evidence.cframe and evidence.position then evidence.cframe = CFrame.new(evidence.position) end
    evidence.payload = {
        pickupType = evidence.pickupType,
        amount = evidence.amount,
        position = evidence.position,
    }
    return evidence
end

State.pickupTypeFromObject = function(obj)
    if typeof(obj) ~= "Instance" then return nil end
    for _, key in ipairs({ "PickupType", "pickupType", "Type", "type", "Kind", "kind" }) do
        local ok, value = pcall(function() return obj:GetAttribute(key) end)
        if ok and value ~= nil then return tostring(value) end
    end
    return obj.Parent and tostring(obj.Parent.Name) or nil
end

local function pickupQueueKey(id, instance, position, pickupType)
    if id ~= nil and tostring(id) ~= "" then return "id:" .. tostring(id) end
    if typeof(instance) == "Instance" then return instance end
    if typeof(position) == "Vector3" then
        return string.format("pos:%d:%d:%d:%s",
            math.floor(position.X * 4 + 0.5), math.floor(position.Y * 4 + 0.5),
            math.floor(position.Z * 4 + 0.5), tostring(pickupType or ""))
    end
    return nil
end

local function clearPickupQueued(entry)
    local key = entry and (entry.queueKey
        or pickupQueueKey(entry.id, entry.instance, entry.position, entry.pickupType))
    if key ~= nil and State.pickupQueued[key] == entry then State.pickupQueued[key] = nil end
    if entry then entry.queueKey = nil end
end

State.setPickupQueued = function(entry)
    if not entry then return nil end
    clearPickupQueued(entry)
    local key = pickupQueueKey(entry.id, entry.instance, entry.position, entry.pickupType)
    entry.queueKey = key
    if key ~= nil then State.pickupQueued[key] = entry end
    return key
end

local function removePickupAt(index)
    local entry = table.remove(State.pickupQueue, index)
    clearPickupQueued(entry)
    return entry
end

local function removePickupEntry(entry)
    for i = #State.pickupQueue, 1, -1 do
        if State.pickupQueue[i] == entry then removePickupAt(i); return true end
    end
    clearPickupQueued(entry)
    return false
end

State.findPendingPickupByPosition = function(position, pickupType, incomingInstance, incomingId)
    if typeof(position) ~= "Vector3" then return nil end
    local wanted = tostring(pickupType or ""):lower():gsub("[^%w]", "")
    local best, bestDistance, inspected = nil, 6, 0
    local generic = { pickups = true, energypickups = true, currencypickups = true,
        droppickups = true, drops = true }
    local incomingLive = typeof(incomingInstance) == "Instance"
        and incomingInstance:IsDescendantOf(Services.Workspace)
    for _, entry in ipairs(State.pickupQueue) do
        if inspected >= 40 then break end
        local entryPosition = type(entry) == "table" and entry.position or nil
        if type(entry) == "table" and typeof(entry.instance) == "Instance"
            and entry.instance:IsDescendantOf(Services.Workspace) then
            local part = pickupPartFromObject(entry.instance) or entry.part
            if part and part:IsDescendantOf(Services.Workspace) then
                entryPosition = part.Position
            end
        end
        if type(entry) == "table" and typeof(entryPosition) == "Vector3"
            and tick() - (entry.firstSeenAt or tick()) <= 8 then
            inspected = inspected + 1
            local entryLive = typeof(entry.instance) == "Instance"
                and entry.instance:IsDescendantOf(Services.Workspace)
            local entryObservedId = entry.id or entry.observedId
            local distinctInstances = incomingLive and entryLive
                and incomingInstance ~= entry.instance
            local distinctIds = incomingId ~= nil and entryObservedId ~= nil
                and tostring(incomingId) ~= tostring(entryObservedId)
            local have = tostring(entry.pickupType or ""):lower():gsub("[^%w]", "")
            local compatible = wanted == "" or have == "" or generic[wanted] or generic[have]
                or wanted == have
                or wanted:find(have, 1, true) ~= nil or have:find(wanted, 1, true) ~= nil
            if compatible and not distinctInstances and not distinctIds then
                local distance = (entryPosition - position).Magnitude
                if distance <= bestDistance then best, bestDistance = entry, distance end
            end
        end
    end
    return best
end

State.deferPickupEvidence = function(id, payload, evidence)
    evidence = type(evidence) == "table" and evidence or {}
    State.pickupDeferredQueue = State.pickupDeferredQueue or {}
    State.pickupDeferredKeys = State.pickupDeferredKeys or {}
    local key = pickupQueueKey(id, nil, evidence.position, evidence.pickupType)
    local existing = key and State.pickupDeferredKeys[key] or nil
    if existing then
        existing.payload = payload or existing.payload
        existing.at = tick()
        return true
    end
    if #State.pickupDeferredQueue >= PICKUP_DEFERRED_CAP then return false end
    local record = { id = id, payload = payload, key = key, at = tick() }
    State.pickupDeferredQueue[#State.pickupDeferredQueue + 1] = record
    if key ~= nil then State.pickupDeferredKeys[key] = record end
    return true
end

State.enqueuePickup = function(id, payload, suppressWake)
    if State.closed or not Settings.collectDrops then return false end
    local evidence = State.pickupEvidenceFromPayload(payload, id)
    local instance = evidence.instance
    local normalizedId = evidence.id
    local position = evidence.position
    local pickupType = evidence.pickupType or State.pickupTypeFromObject(instance)
    -- EnergyPickups contains static Attachment spawn markers. The native
    -- controller materializes their real collectible Parts under Pickups; the
    -- marker itself has no touch target and must never occupy the live queue.
    if typeof(instance) == "Instance" and instance:IsA("Attachment")
        and instance.Parent and instance.Parent.Name == "EnergyPickups" then return false end
    if normalizedId == nil and instance == nil and position == nil then return false end
    local idKey = normalizedId and pickupQueueKey(normalizedId, nil) or nil
    local instanceKey = instance and pickupQueueKey(nil, instance) or nil
    local positionKey = position and pickupQueueKey(nil, nil, position, pickupType) or nil
    if normalizedId and State.pickupClaimedIds then
        local claimedKey = tostring(normalizedId)
        local claimedAt = State.pickupClaimedIds[claimedKey]
        local instanceAlive = typeof(instance) == "Instance"
            and instance:IsDescendantOf(Services.Workspace)
        if claimedAt and tick() - claimedAt <= 2 and not instanceAlive then return false end
        if claimedAt then State.pickupClaimedIds[claimedKey] = nil end
    end

    local idEntry = idKey and State.pickupQueued[idKey] or nil
    local instanceEntry = instanceKey and State.pickupQueued[instanceKey] or nil
    local positionEntry = positionKey and State.pickupQueued[positionKey] or nil
    if not positionEntry and position then
        positionEntry = State.findPendingPickupByPosition(position, pickupType, instance, normalizedId)
    end
    local distinctLiveSameId = idEntry and typeof(instance) == "Instance"
        and instance:IsDescendantOf(Services.Workspace)
        and typeof(idEntry.instance) == "Instance"
        and idEntry.instance:IsDescendantOf(Services.Workspace)
        and idEntry.instance ~= instance
    if distinctLiveSameId then
        -- Preserve both concrete objects. The second stays on its Instance key
        -- and uses correlated physical proof instead of colliding by id.
        idEntry, positionEntry = nil, nil
    end
    local existing = instanceEntry or idEntry or positionEntry
    for _, duplicate in ipairs({ idEntry, instanceEntry, positionEntry }) do
        if duplicate and existing and duplicate ~= existing then
            existing.firstSeenAt = math.min(existing.firstSeenAt or tick(), duplicate.firstSeenAt or tick())
            existing.attempts = math.min(existing.attempts or 0, duplicate.attempts or 0)
            removePickupEntry(duplicate)
        end
    end
    if existing then
        local incomingLive = typeof(instance) == "Instance"
            and instance:IsDescendantOf(Services.Workspace)
        local existingLive = typeof(existing.instance) == "Instance"
            and existing.instance:IsDescendantOf(Services.Workspace)
        if incomingLive and existing.instance ~= instance and not existingLive then
            -- IDs can be reused after a world object dies. Never let the new
            -- generation inherit an old disappearance/touch proof.
            existing.instance = instance
            existing.part = pickupPartFromObject(instance)
            existing.position = position
            existing.cframe = evidence.cframe
            existing.firstSeenAt = tick()
            existing.attempts = 0
            existing.retryAt = 0
            existing.pendingClaim = nil
            existing.touchPending = nil
            existing.forcePhysical = nil
        end
        if normalizedId and not distinctLiveSameId then existing.id = normalizedId end
        if distinctLiveSameId then
            existing.id = nil
            existing.observedId = normalizedId
            existing.forcePhysical = true
        end
        if instance and not existing.instance then
            existing.instance = instance
            existing.part = pickupPartFromObject(instance)
        end
        existing.position = existing.position or position
        existing.cframe = existing.cframe or evidence.cframe
        existing.pickupType = existing.pickupType or pickupType
        existing.amount = existing.amount or evidence.amount
        existing.payload = existing.payload or evidence.payload
        State.setPickupQueued(existing)
        if not suppressWake and State.requestPickupWake then
            State.requestPickupWake("enqueue-update")
        end
        return false
    end
    if #State.pickupQueue >= PICKUP_QUEUE_CAP then
        local evictIndex
        local now = tick()
        for i, queued in ipairs(State.pickupQueue) do
            local queuedInstanceLive = type(queued) == "table"
                and typeof(queued.instance) == "Instance"
                and queued.instance:IsDescendantOf(Services.Workspace)
            local queuedPartLive = type(queued) == "table"
                and typeof(queued.part) == "Instance"
                and queued.part:IsDescendantOf(Services.Workspace)
            local stale = type(queued) ~= "table" or queued.confirmed == true
                or ((queued.instance ~= nil or queued.part ~= nil)
                    and not queuedInstanceLive and not queuedPartLive)
                or (not queuedInstanceLive and not queuedPartLive
                    and now - (queued.firstSeenAt or now) > PICKUP_ENTRY_TTL)
            if stale then evictIndex = i; break end
        end
        if evictIndex then
            removePickupAt(evictIndex)
        else
            -- The object is not destroyed or marked claimed: it remains in the
            -- world and the rotating reconciliation pass retries admission after
            -- the current bounded queue drains.
            if instance == nil then
                State.deferPickupEvidence(normalizedId, payload, evidence)
            end
            if not suppressWake and State.requestPickupWake then
                State.requestPickupWake("queue-cap")
            end
            return false
        end
    end
    local entry = {
        id = distinctLiveSameId and nil or normalizedId,
        instance = instance,
        part = pickupPartFromObject(instance),
        position = position,
        cframe = evidence.cframe,
        pickupType = pickupType,
        amount = evidence.amount,
        payload = evidence.payload,
        attempts = 0,
        retryAt = 0,
        firstSeenAt = tick(),
        forcePhysical = distinctLiveSameId or nil,
        observedId = distinctLiveSameId and normalizedId or nil,
    }
    State.pickupQueue[#State.pickupQueue + 1] = entry
    State.setPickupQueued(entry)
    if not suppressWake and State.requestPickupWake then State.requestPickupWake("enqueue-new") end
    return true
end

State.drainDeferredPickups = function()
    local deferred = State.pickupDeferredQueue
    if type(deferred) ~= "table" or #deferred == 0 then return 0 end
    State.pickupDeferredKeys = State.pickupDeferredKeys or {}
    local drained = 0
    while #deferred > 0 and #State.pickupQueue < PICKUP_QUEUE_CAP do
        local record = table.remove(deferred, 1)
        if record.key ~= nil and State.pickupDeferredKeys[record.key] == record then
            State.pickupDeferredKeys[record.key] = nil
        end
        if tick() - (record.at or tick()) <= PICKUP_ENTRY_TTL then
            State.enqueuePickup(record.id, record.payload, true)
            drained = drained + 1
        end
    end
    return drained
end

State.confirmPickupEntry = function(entry, reason)
    if type(entry) ~= "table" or entry.confirmed then return false end
    entry.confirmed = true
    if entry.id ~= nil then
        local key = tostring(entry.id)
        State.pickupClaimedIds = State.pickupClaimedIds or {}
        State.pickupClaimedOrder = State.pickupClaimedOrder or {}
        State.pickupClaimedIds[key] = tick()
        State.pickupClaimedOrder[#State.pickupClaimedOrder + 1] = key
        if #State.pickupClaimedOrder > PICKUP_QUEUE_CAP then
            local old = table.remove(State.pickupClaimedOrder, 1)
            State.pickupClaimedIds[old] = nil
        end
    end
    removePickupEntry(entry)
    UI.bumpActionCounter("pickup", 1)
    return true
end

State.removePickupInstance = function(obj)
    for i = #State.pickupQueue, 1, -1 do
        local entry = State.pickupQueue[i]
        if entry.instance == obj then
            if entry.pendingClaim or entry.touchPending then
                State.confirmPickupEntry(entry, "instance-removed-after-attempt")
            else
                -- Natural despawn is not evidence that this script claimed it.
                removePickupAt(i)
            end
        end
    end
end

local function pickupFolderNameKnown(name)
    for _, expected in ipairs(PICKUP_FOLDERS) do
        if name == expected then return true end
    end
    return false
end

State.bindPickupFolder = function(folder)
    if not (folder and folder.Parent) then return end
    local record = cachedPickupFolders[folder]
    if not record then
        record = { bound = false, seedEpoch = nil }
        cachedPickupFolders[folder] = record
    end
    local epoch = State.pickupSeedEpoch or 0
    if record.seedEpoch ~= epoch then
        record.seedEpoch = epoch
        for _, obj in ipairs(folder:GetChildren()) do
            local id = pickupIdFromObject(obj)
            State.enqueuePickup(id, obj)
        end
    end
    if record.bound then return end
    record.bound = true
    UI.trackConnection(folder.ChildAdded:Connect(function(obj)
        if Settings.collectDrops and not State.closed then
            local id = pickupIdFromObject(obj)
            State.enqueuePickup(id, obj)
        end
    end))
    UI.trackConnection(folder.ChildRemoved:Connect(function(obj)
        State.removePickupInstance(obj)
    end))
end

State.bindPickupPlot = function(plot)
    if not (plot and plot.Parent and player
        and plot.Name == "Plot_" .. tostring(player.UserId)) then return end
    State.pickupPlotRecords = State.pickupPlotRecords or setmetatable({}, { __mode = "k" })
    local record = State.pickupPlotRecords[plot]
    if not record then
        record = { bound = false, seedEpoch = nil }
        State.pickupPlotRecords[plot] = record
    end
    local epoch = State.pickupSeedEpoch or 0
    if record.seedEpoch ~= epoch then
        record.seedEpoch = epoch
        for _, name in ipairs(PICKUP_FOLDERS) do
            local folder = plot:FindFirstChild(name)
            if folder then State.bindPickupFolder(folder) end
        end
    end
    if record.bound then return end
    record.bound = true
    UI.trackConnection(plot.ChildAdded:Connect(function(obj)
        if Settings.collectDrops and pickupFolderNameKnown(obj.Name) then State.bindPickupFolder(obj) end
    end))
end

State.bindPickupPlotsRoot = function(plots)
    if not (plots and plots.Parent and player) then return end
    State.pickupPlotsRootRecords = State.pickupPlotsRootRecords or setmetatable({}, { __mode = "k" })
    local plot = plots:FindFirstChild("Plot_" .. tostring(player.UserId))
    if plot then State.bindPickupPlot(plot) end
    if State.pickupPlotsRootRecords[plots] then return end
    State.pickupPlotsRootRecords[plots] = true
    UI.trackConnection(plots.ChildAdded:Connect(function(obj)
        if Settings.collectDrops and obj.Name == "Plot_" .. tostring(player.UserId) then
            State.bindPickupPlot(obj)
        end
    end))
end

State.schedulePickupFolderScan = function()
    if State.closed or not Settings.collectDrops then return end
    local epoch = State.pickupSeedEpoch or 0
    if State.pickupFolderSeededEpoch == epoch then return end
    State.pickupFolderSeededEpoch = epoch
    local visited = 0
    for _, name in ipairs(PICKUP_FOLDERS) do
        local folder = Services.Workspace:FindFirstChild(name)
        visited = visited + 1
        if folder then State.bindPickupFolder(folder) end
    end
    local plots = Services.Workspace:FindFirstChild("PlayerPlots")
    if plots then State.bindPickupPlotsRoot(plots); visited = visited + 1 end
    if not State.pickupRootWatchArmed then
        State.pickupRootWatchArmed = true
        UI.trackConnection(Services.Workspace.ChildAdded:Connect(function(obj)
            if not Settings.collectDrops then return end
            if pickupFolderNameKnown(obj.Name) then State.bindPickupFolder(obj)
            elseif obj.Name == "PlayerPlots" then State.bindPickupPlotsRoot(obj) end
        end))
    end
    if Settings.perfDiag then State.perfScan("pickupRoots", visited) end
end

-- A low-frequency reconciliation keeps live physical entries recoverable even
-- when a server leaves them in-place after a failed touch. Event wakes remain
-- the primary path; this is only the same 0.65s loop's bounded safety net.
State.reconcilePickupFolders = function(force)
    local now = tick()
    if not force and now - (State.pickupLastReconcileAt or 0) < 3 then return 0 end
    State.pickupLastReconcileAt = now
    local inspected, added = 0, 0
    State.pickupReconcileCursor = State.pickupReconcileCursor
        or setmetatable({}, { __mode = "k" })
    local folders = {}
    for folder in pairs(cachedPickupFolders) do
        if folder and folder:IsDescendantOf(Services.Workspace) then
            folders[#folders + 1] = folder
        end
    end
    local folderCount = #folders
    local folderStart = folderCount > 0
        and ((State.pickupReconcileFolderCursor or 0) % folderCount) + 1 or 1
    local folderBudget = math.max(1, math.floor(200 / math.max(folderCount, 1)))
    local visitedFolders = 0
    while visitedFolders < folderCount and inspected < 200 do
        local folderIndex = ((folderStart - 1 + visitedFolders) % folderCount) + 1
        local folder = folders[folderIndex]
        if folder and folder:IsDescendantOf(Services.Workspace) then
            local children = folder:GetChildren()
            local count = #children
            local start = count > 0
                and ((State.pickupReconcileCursor[folder] or 0) % count) + 1 or 1
            local visitedHere = 0
            while visitedHere < count and visitedHere < folderBudget and inspected < 200 do
                local index = ((start - 1 + visitedHere) % count) + 1
                local obj = children[index]
                visitedHere = visitedHere + 1
                inspected = inspected + 1
                local before = #State.pickupQueue
                State.enqueuePickup(pickupIdFromObject(obj), obj, true)
                if #State.pickupQueue > before then added = added + 1 end
                State.pickupReconcileCursor[folder] = index
            end
        end
        visitedFolders = visitedFolders + 1
        State.pickupReconcileFolderCursor = folderIndex
    end
    if Settings.perfDiag and inspected > 0 then State.perfScan("pickupReconcile", inspected) end
    return added
end

local function desyncGuardDiag()
    if not Settings.perfDiag or (State.desyncGuardDiagCount or 0) >= 6 then return end
    State.desyncGuardDiagCount = (State.desyncGuardDiagCount or 0) + 1
    UI.log("[DesyncGuard] delayed pickup/grid overlap", "Energy", "DEBUG")
end

-- Server claim path: pcall success is only a local dispatch result. RemoteEvent
-- claims remain queued until disappearance/resource change; RemoteFunction true
-- is an immediate server response.
local function claimPickup(entry)
    if type(entry) ~= "table" or entry.id == nil or not Data.Events.ClaimPickup then return false, false end
    local key = tostring(entry.id)
    State.pickupClaimedIds = State.pickupClaimedIds or {}
    local claimedAt = State.pickupClaimedIds[key]
    local instanceAlive = typeof(entry.instance) == "Instance"
        and entry.instance:IsDescendantOf(Services.Workspace)
    if claimedAt and tick() - claimedAt <= 2 and not instanceAlive then return false, true end
    if claimedAt then State.pickupClaimedIds[key] = nil end
    local fired, response = fireEvent(Data.Events.ClaimPickup,
        "Pickup:" .. key, 0.03, key)
    if not fired then
        entry.attempts = (entry.attempts or 0) + 1
        entry.retryAt = tick() + 0.55
        return false, false
    end
    entry.attempts = (entry.attempts or 0) + 1
    entry.pendingClaim = true
    entry.retryAt = tick() + 0.55

    local acknowledged = response == true or (type(response) == "table"
        and (caseValue(response, "Success") == true or caseValue(response, "Claimed") == true
            or caseValue(response, "Collected") == true))
    if Data.Events.ClaimPickup:IsA("RemoteFunction") and acknowledged then
        return true, State.confirmPickupEntry(entry, "remote-response")
    end
    local instanceAlive = typeof(entry.instance) == "Instance"
        and entry.instance:IsDescendantOf(Services.Workspace)
    if entry.instance and not instanceAlive then
        return true, State.confirmPickupEntry(entry, "instance-disappeared")
    end
    return true, false
end

local function pickupEntryPhysicalState(entry)
    if type(entry) ~= "table" then return false, false, false end
    local instanceLive = typeof(entry.instance) == "Instance"
        and entry.instance:IsDescendantOf(Services.Workspace)
    local partLive = typeof(entry.part) == "Instance"
        and entry.part:IsDescendantOf(Services.Workspace)
    return instanceLive or partLive, instanceLive, partLive
end

local function cleanupPickupQueue()
    local now = tick()
    for i = #State.pickupQueue, 1, -1 do
        local entry = State.pickupQueue[i]
        if type(entry) ~= "table" then
            removePickupAt(i)
        else
            local handled, remove = false, false
            if typeof(entry.instance) == "Instance"
                and entry.instance:IsDescendantOf(Services.Workspace) then
                local refreshedPart = pickupPartFromObject(entry.instance)
                if refreshedPart and refreshedPart ~= entry.part then
                    entry.part = refreshedPart
                    entry.touchPending = nil
                end
            end
            local live, instanceLive, partLive = pickupEntryPhysicalState(entry)
            local attempted = entry.pendingClaim or entry.touchPending

            -- A proof is tied to this exact world object. Currency changes are
            -- deliberately excluded because one pickup could otherwise confirm
            -- every pending entry of the same type.
            local instanceGone = entry.instance ~= nil and not instanceLive
            local partGone = entry.part ~= nil and not partLive
                and (entry.instance == nil or not instanceLive)
            if attempted and (instanceGone or partGone) then
                State.confirmPickupEntry(entry, instanceGone
                    and "instance-disappeared" or "part-disappeared")
                handled = true
            end

            if not handled and not entry.id then
                local instance = entry.instance
                if instance == nil and typeof(entry.position) == "Vector3" then
                    -- Position-only SpawnPickup evidence waits boundedly for the
                    -- compatible ChildAdded proof.
                elseif not instanceLive then
                    remove = not attempted
                else
                    entry.part = pickupPartFromObject(instance) or entry.part
                    live, instanceLive, partLive = pickupEntryPhysicalState(entry)
                    local discoveredId = pickupIdFromObject(instance)
                        or (entry.part and pickupIdFromObject(entry.part))
                    if discoveredId ~= nil then
                        discoveredId = tostring(discoveredId)
                        if State.pickupClaimedIds then
                            -- A live object with a reused id is new evidence, not
                            -- an old successful claim.
                            State.pickupClaimedIds[discoveredId] = nil
                        end
                        local idKey = pickupQueueKey(discoveredId, nil)
                        local other = State.pickupQueued[idKey]
                        if other and other ~= entry then
                            local otherLive = typeof(other.instance) == "Instance"
                                and other.instance:IsDescendantOf(Services.Workspace)
                            if instanceLive and not otherLive then
                                other.instance = entry.instance
                                other.part = entry.part
                                other.position = entry.position
                                other.cframe = entry.cframe
                                other.firstSeenAt = entry.firstSeenAt or now
                                other.attempts = 0
                                other.retryAt = 0
                                other.pendingClaim = nil
                                other.touchPending = nil
                                other.forcePhysical = nil
                                State.setPickupQueued(other)
                                remove = true
                            elseif instanceLive and otherLive
                                and other.instance ~= entry.instance then
                                -- Two simultaneous objects exposing the same id
                                -- remain distinct; retain this one on its instance
                                -- key and use correlated physical proof.
                                entry.forcePhysical = true
                            else
                                other.position = other.position or entry.position
                                other.firstSeenAt = math.min(other.firstSeenAt or now,
                                    entry.firstSeenAt or now)
                                remove = true
                            end
                        else
                            entry.id = discoveredId
                            State.setPickupQueued(entry)
                        end
                    end
                end
            end

            if not handled and not remove then
                local expired = now - (entry.firstSeenAt or now) > PICKUP_ENTRY_TTL
                local attemptsExhausted = (entry.attempts or 0) >= PICKUP_MAX_ATTEMPTS
                    and now >= (entry.retryAt or 0)
                if live then
                    -- Never discard a real, still-unclaimed object. Re-arm it
                    -- with bounded backoff so the fallback loop can retry.
                    if expired then entry.firstSeenAt = now end
                    if attemptsExhausted then
                        entry.pendingClaim = nil
                        entry.touchPending = nil
                        if partLive then entry.forcePhysical = true end
                        entry.attempts = 0
                        entry.retryAt = now + 1.5
                    end
                elseif expired or attemptsExhausted then
                    remove = true
                end
            end
            if not handled and remove then removePickupAt(i) end
        end
    end
end

local function eligiblePhysicalPickupPart(entry)
    local part = type(entry) == "table" and entry.part or nil
    if typeof(part) ~= "Instance" or not part:IsDescendantOf(Services.Workspace) then return nil end
    local name = tostring((entry.instance and entry.instance.Name) or part.Name):lower()
    local bad = name == "collect" or name:find("box", 1, true)
        or name:find("generator", 1, true) or name:find("tank", 1, true)
        or name:find("button", 1, true)
    return not bad and part or nil
end

State.resolveNativePickupCollector = function(force)
    local remote = Data.Events.ClaimPickup
    if not remote then return nil end
    if not force and type(State.nativePickupCollector) == "function"
        and type(State.nativePickupMap) == "table" and State.nativePickupRemote == remote then
        return State.nativePickupCollector, State.nativePickupMap
    end
    if not force and tick() - (State.nativePickupResolveAt or 0) < 2 then return nil end
    State.nativePickupResolveAt = tick()
    State.nativePickupCollector, State.nativePickupMap, State.nativePickupRemote = nil, nil, nil
    local getCons = getconnections or get_signal_cons
    local getUps = debug and debug.getupvalues or getupvalues
    if type(getCons) ~= "function" or type(getUps) ~= "function" then return nil end
    local okConnections, connections = pcall(getCons, Services.RunService.PostSimulation)
    if not okConnections or type(connections) ~= "table" then return nil end
    for _, connection in ipairs(connections) do
        local okFunction, fn = pcall(function() return connection.Function end)
        if okFunction and type(fn) == "function" then
            local okOuter, outer = pcall(getUps, fn)
            if okOuter and type(outer) == "table" and typeof(outer[1]) == "Instance"
                and type(outer[2]) == "table" and type(outer[3]) == "function" then
                local map, collector = outer[2], outer[3]
                local okInner, inner = pcall(getUps, collector)
                local hasMap, hasRemote = false, false
                if okInner and type(inner) == "table" then
                    for _, value in pairs(inner) do
                        hasMap = hasMap or value == map
                        hasRemote = hasRemote or value == remote
                    end
                end
                if hasMap and hasRemote then
                    State.nativePickupCollector, State.nativePickupMap = collector, map
                    State.nativePickupRemote = remote
                    return collector, map
                end
            end
        end
    end
    return nil
end

State.nativePickupRecord = function(map, entry)
    if type(map) ~= "table" or type(entry) ~= "table" or entry.id == nil then return nil end
    local key = tostring(entry.id)
    local record = map[key]
    if record == nil then key, record = entry.id, map[entry.id] end
    if type(record) ~= "table" then return nil, key end
    local nativePart = caseValue(record, "Part")
    local entryPart = entry.part or pickupPartFromObject(entry.instance)
    local coherent = typeof(nativePart) == "Instance" and nativePart:IsDescendantOf(Services.Workspace)
        and ((entryPart == nativePart) or (entry.instance == nativePart))
    if not coherent and typeof(entry.instance) == "Instance" and typeof(nativePart) == "Instance" then
        coherent = nativePart:IsDescendantOf(entry.instance) or entry.instance:IsDescendantOf(nativePart)
    end
    return record, key, coherent
end

State.syncNativePickupQueue = function(map)
    if type(map) ~= "table" then return 0 end
    local idByPart, queuedPart = {}, {}
    local synced, visited = 0, 0
    for id, record in pairs(map) do
        visited = visited + 1
        local part = type(record) == "table" and caseValue(record, "Part") or nil
        if typeof(part) == "Instance" and part:IsDescendantOf(Services.Workspace) then
            idByPart[part] = tostring(id)
        end
    end
    for _, entry in ipairs(State.pickupQueue) do
        visited = visited + 1
        if type(entry) == "table" then
            local part = entry.part or pickupPartFromObject(entry.instance)
            if typeof(part) == "Instance" and part:IsDescendantOf(Services.Workspace) then
                entry.part = part
                queuedPart[part] = true
                local id = idByPart[part]
                if id and tostring(entry.id or "") ~= id then
                    entry.id, entry.observedId, entry.forcePhysical = id, nil, nil
                    State.setPickupQueued(entry)
                    synced = synced + 1
                end
            end
        end
    end
    for part, id in pairs(idByPart) do
        if not queuedPart[part] and #State.pickupQueue < PICKUP_QUEUE_CAP then
            local before = #State.pickupQueue
            State.enqueuePickup(id, part, true)
            if #State.pickupQueue > before then
                queuedPart[part] = true
                synced = synced + 1
            end
        end
    end
    if Settings.perfDiag and visited > 0 then State.perfScan("pickupNativeSync", visited) end
    return synced
end

local function takePickupIds(limit)
    local batch, now = {}, tick()
    for _, entry in ipairs(State.pickupQueue) do
        if #batch >= limit then break end
        if entry.id and not entry.pendingClaim and not entry.confirmed
            and entry.queueKey ~= nil and State.pickupQueued[entry.queueKey] == entry
            and (entry.retryAt or 0) <= now then
            batch[#batch + 1] = entry
        end
    end
    return batch
end

-- The physical fallback (a step onto a pickup, used only when the game's own
-- pickup collector cannot be reached) never targets the active Obby course:
-- course pickups are claimed from where the player stands, never by moving.
State.pointInsideObbyCourse = function(position)
    local folder = Services.Workspace:FindFirstChild("ActiveObby")
    local model = folder and folder:FindFirstChildWhichIsA("Model")
    if not (model and typeof(position) == "Vector3") then return false end
    local bounds = State.obbyCourseBounds
    if not bounds or bounds.model ~= model then
        local ok, cf, size = pcall(function() return model:GetBoundingBox() end)
        if not ok or typeof(cf) ~= "CFrame" or typeof(size) ~= "Vector3" then return false end
        bounds = { model = model, cf = cf, half = size / 2 + Vector3.new(8, 8, 8) }
        State.obbyCourseBounds = bounds
    end
    local p = bounds.cf:PointToObjectSpace(position)
    return math.abs(p.X) <= bounds.half.X and math.abs(p.Y) <= bounds.half.Y
        and math.abs(p.Z) <= bounds.half.Z
end

local function physicalPickupCandidates(root, limit, priorityEntries)
    local candidates, now = {}, tick()
    for _, entry in ipairs(State.pickupQueue) do
        local part = eligiblePhysicalPickupPart(entry)
        if part and not entry.confirmed and not State.pointInsideObbyCourse(part.Position)
            and entry.queueKey ~= nil and State.pickupQueued[entry.queueKey] == entry
            and (entry.retryAt or 0) <= now then
            candidates[#candidates + 1] = {
                entry = entry,
                part = part,
                distance = (part.Position - root.Position).Magnitude,
                priority = priorityEntries and priorityEntries[entry] and 0 or 1,
            }
        end
    end
    table.sort(candidates, function(a, b)
        if a.priority ~= b.priority then return a.priority < b.priority end
        return a.distance < b.distance
    end)
    while #candidates > limit do table.remove(candidates) end
    return candidates
end

local function collectPhysicalPickupGroup(limit, priorityEntries)
    if limit <= 0 or State.closed or not State.running or not Settings.collectDrops then return 0, 0 end
    if State.obbyBusy or State.characterCFrameOwner
        or (State.gridEnergyBusyUntil and tick() < State.gridEnergyBusyUntil) then return 0, 0 end
    if State.lastAnyGridRemoteAt and tick() - State.lastAnyGridRemoteAt < 0.08 then
        desyncGuardDiag()
        return 0, 0
    end

    local character = player and player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not (root and root.Parent and humanoid and humanoid.Health > 0) then return 0, 0 end
    local selected = physicalPickupCandidates(root, limit, priorityEntries)
    if #selected == 0 then return 0, 0 end

    local original = {
        cframe = root.CFrame,
        linearVelocity = root.AssemblyLinearVelocity,
        angularVelocity = root.AssemblyAngularVelocity,
        autoRotate = humanoid.AutoRotate,
    }
    local camera = Services.Workspace.CurrentCamera
    if camera then
        original.camera = {
            instance = camera,
            cameraType = camera.CameraType,
            cameraSubject = camera.CameraSubject,
            cframe = camera.CFrame,
        }
    end
    local localTransparency = {}
    local stepSignal = Services.RunService.PostSimulation or Services.RunService.Heartbeat
    State.characterCFrameOwner = "pickup"
    State.lastPickupTeleportAt = tick()
    local moved = {}
    local moveOk = xpcall(function()
        for _, part in ipairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                localTransparency[part] = part.LocalTransparencyModifier
                part.LocalTransparencyModifier = 1
            end
        end
        humanoid.AutoRotate = false
        root.AssemblyLinearVelocity = Vector3.new()
        root.AssemblyAngularVelocity = Vector3.new()
        if camera then
            camera.CameraType = Enum.CameraType.Scriptable
            camera.CFrame = original.camera.cframe
        end

        for _, record in ipairs(selected) do
            if State.closed or not Settings.collectDrops or player.Character ~= character
                or not root.Parent then break end
            local entry = record.entry
            if not entry.confirmed and entry.queueKey ~= nil
                and State.pickupQueued[entry.queueKey] == entry
                and record.part and record.part:IsDescendantOf(Services.Workspace) then
                root.CFrame = CFrame.new(record.part.Position + Vector3.new(0, 2, 0))
                entry.touchPending = true
                moved[#moved + 1] = record
                local waitStarted = Settings.perfDiag and os.clock() or nil
                stepSignal:Wait()
                if waitStarted then
                    local active = State.perfActiveSamples
                        and State.perfActiveSamples[coroutine.running()]
                    if active then active.excluded = active.excluded + os.clock() - waitStarted end
                end
            end
        end
    end, debug.traceback)

    -- finally: every local visual/motion change is restored even after an
    -- executor error, character change, or toggle-off during the burst.
    local restored = false
    if root and root.Parent and player.Character == character then
        restored = pcall(function()
            root.CFrame = original.cframe
            root.AssemblyLinearVelocity = original.linearVelocity
            root.AssemblyAngularVelocity = original.angularVelocity
            humanoid.AutoRotate = original.autoRotate
        end)
    end
    if original.camera and original.camera.instance
        and original.camera.instance == Services.Workspace.CurrentCamera then
        pcall(function()
            local saved = original.camera
            saved.instance.CameraSubject = saved.cameraSubject
            saved.instance.CameraType = saved.cameraType
            saved.instance.CFrame = saved.cframe
        end)
    end
    for part, value in pairs(localTransparency) do
        pcall(function() part.LocalTransparencyModifier = value end)
    end
    State.lastPickupTeleportAt = tick()
    if State.characterCFrameOwner == "pickup" then State.characterCFrameOwner = nil end
    if State.obbyWakeAfterCFrame then
        State.obbyWakeAfterCFrame = nil
        if Settings.handleObstacleCourse and State.requestObbyWake then
            State.requestObbyWake("cframe-owner-released")
        end
    end

    local confirmed = 0
    for _, record in ipairs(moved) do
        local entry = record.entry
        if not entry.confirmed and entry.queueKey ~= nil
            and State.pickupQueued[entry.queueKey] == entry then
            local instanceAlive = typeof(entry.instance) == "Instance"
                and entry.instance:IsDescendantOf(Services.Workspace)
            local partAlive = record.part and record.part:IsDescendantOf(Services.Workspace)
            local instanceGone = entry.instance ~= nil and not instanceAlive
            local partGone = record.part ~= nil and not partAlive
                and (entry.instance == nil or not instanceAlive)
            if instanceGone or partGone then
                if State.confirmPickupEntry(entry, "physical-disappeared") then
                    confirmed = confirmed + 1
                end
            else
                -- Native PickupController destroys the claimed Part after 1.5s.
                -- Keep the exact-object proof armed past that window so the same
                -- physical group is not touched/restored a second time.
                entry.attempts = (entry.attempts or 0) + 1
                entry.retryAt = tick() + 1.75
            end
        end
    end
    return #moved, confirmed, moveOk, restored
end

local function hasActionablePickup()
    local now = tick()
    if type(State.pickupDeferredQueue) == "table" and #State.pickupDeferredQueue > 0
        and #State.pickupQueue < PICKUP_QUEUE_CAP then return true end
    for _, entry in ipairs(State.pickupQueue) do
        if type(entry) == "table" and (entry.retryAt or 0) <= now then
            local partLive = typeof(entry.part) == "Instance"
                and entry.part:IsDescendantOf(Services.Workspace)
            if entry.id ~= nil or partLive then return true end
        end
    end
    return false
end

-- Coalesce every event into exactly one persistent worker. A wake received
-- while it owns the queue is remembered, never dropped.
State.requestPickupWake = function(_reason)
    if State.closed or not State.running or not Settings.collectDrops then return false end
    State.pickupWakePending = true
    if State.pickupWorkerBusy or State.pickupWakeQueued then return true end
    State.pickupWakeQueued = true
    task.defer(function()
        State.pickupWakeQueued = false
        if not State.closed and State.running and Settings.collectDrops
            and State.processPickupBatch then State.perfCall("pickup", State.processPickupBatch) end
    end)
    return true
end

-- Single worker for both routes. Each pass owns at most ten distinct entries;
-- further actionable work immediately coalesces into the next pass. Physical
-- entries still share one and only one final CFrame restore per group.
State.processPickupBatch = function()
    if State.closed or not State.running or not Settings.collectDrops then return 0 end
    if State.pickupWorkerBusy then
        State.pickupWakePending = true
        return 0
    end
    State.pickupWorkerBusy = true
    State.pickupWakePending = false
    local processed, remoteConfirmed, physicalConfirmed = 0, 0, 0
    local nativeAttempted, nativeConfirmed = 0, 0
    local ok, err = xpcall(function()
        State.schedulePickupFolderScan()
        cleanupPickupQueue()
        if State.drainDeferredPickups then State.drainDeferredPickups() end
        if State.reconcilePickupFolders then State.reconcilePickupFolders(false) end
        local limit = PICKUP_BATCH_LIMIT
        local collector, nativeMap = State.resolveNativePickupCollector(false)
        local collectorAvailable = type(collector) == "function" and type(nativeMap) == "table"
        if collectorAvailable then State.syncNativePickupQueue(nativeMap) end
        local ids = Data.Events.ClaimPickup and takePickupIds(limit) or {}
        local remoteEntries, fallbackPriority, nativeCleanup = {}, {}, {}
        local physicalAllowed = not collectorAvailable
        for _, entry in ipairs(ids) do
            if State.closed or not Settings.collectDrops then
                break
            end
            if not entry.confirmed and entry.queueKey ~= nil
                and State.pickupQueued[entry.queueKey] == entry then
                if collectorAvailable then
                    local record, key, coherent = State.nativePickupRecord(nativeMap, entry)
                    if record ~= nil then
                        processed = processed + 1
                        if coherent and (nativeMap[key] == record) then
                            nativeAttempted = nativeAttempted + 1
                            entry.attempts = (entry.attempts or 0) + 1
                            local fired = fireEvent(Data.Events.ClaimPickup,
                                "Pickup:" .. tostring(key), 0.03, key)
                            if fired and nativeMap[key] == record then
                                -- The verified game collector removes this exact
                                -- map record before sending ClaimPickup. Mirror only
                                -- that state transition; its per-item UI effects and
                                -- task.delay are the measured source of the hitch.
                                nativeMap[key] = nil
                                local part = caseValue(record, "Part")
                                if typeof(part) == "Instance" then
                                    local originalLtm = part.LocalTransparencyModifier
                                    pcall(function() part.LocalTransparencyModifier = 1 end)
                                    nativeCleanup[#nativeCleanup + 1] = {
                                        part = part,
                                        localTransparency = originalLtm,
                                    }
                                end
                                State.nativeClaim = (State.nativeClaim or 0) + 1
                                if State.confirmPickupEntry(entry, "native-remote") then
                                    nativeConfirmed = nativeConfirmed + 1
                                end
                            else
                                entry.pendingClaim = nil
                                entry.retryAt = tick() + 0.35
                            end
                        else
                            entry.retryAt = tick() + 0.25
                        end
                    elseif not entry.forcePhysical then
                        processed = processed + 1
                        local fired = claimPickup(entry)
                        if fired then
                            remoteEntries[#remoteEntries + 1] = entry
                        else
                            entry.pendingClaim = nil
                            entry.retryAt = tick() + 0.45
                        end
                    else
                        entry.retryAt = tick() + 0.25
                    end
                elseif eligiblePhysicalPickupPart(entry) then
                    processed = processed + 1
                    entry.pendingClaim = nil
                    entry.forcePhysical = true
                    entry.retryAt = 0
                    fallbackPriority[entry] = true
                end
            end
        end

        if nativeAttempted > 0 then
            State.nativeBatch = (State.nativeBatch or 0) + 1
        end
        if #nativeCleanup > 0 then
            task.defer(function()
                for _, cleanup in ipairs(nativeCleanup) do
                    local part = cleanup.part
                    if part and part.Parent then
                        local destroyed = pcall(function() part:Destroy() end)
                        if not destroyed and part.Parent then
                            pcall(function()
                                part.LocalTransparencyModifier = cleanup.localTransparency
                            end)
                        end
                    end
                end
            end)
        end

        -- Remote-only entries share one confirmation window and never fall back
        -- physically while the verified native collector remains available.
        if #remoteEntries > 0 then
            State.perfYield(PICKUP_REMOTE_CONFIRM_DELAY)
            cleanupPickupQueue()
        end
        for _, entry in ipairs(remoteEntries) do
            if entry.confirmed then
                remoteConfirmed = remoteConfirmed + 1
            elseif entry.queueKey ~= nil and State.pickupQueued[entry.queueKey] == entry then
                entry.pendingClaim = nil
                entry.retryAt = tick() + 0.45
            end
        end

        local fallbackCount = 0
        for _ in pairs(fallbackPriority) do fallbackCount = fallbackCount + 1 end
        local physicalLimit = physicalAllowed
            and (fallbackCount + math.max(0, limit - processed)) or 0
        local touched, confirmed = collectPhysicalPickupGroup(physicalLimit, fallbackPriority)
        processed = math.max(processed, nativeAttempted + #remoteEntries + touched)
        physicalConfirmed = confirmed
        if Settings.perfDiag and processed > 0 then
            UI.log(string.format("[Pickup] native=%d/%d remote=%d physical=%d/%d queued=%d",
                nativeConfirmed, nativeAttempted, remoteConfirmed, physicalConfirmed,
                touched, #State.pickupQueue), "Pickup", "DEBUG")
        end
    end, debug.traceback)
    local wakePending = State.pickupWakePending == true
    State.pickupWorkerBusy = false
    if not ok and Settings.perfDiag then
        UI.log("[Pickup] worker error: " .. tostring(err), "Pickup", "DEBUG")
    end
    if not State.closed and State.running and Settings.collectDrops
        and (wakePending or (processed > 0 and hasActionablePickup())) then
        State.requestPickupWake("coalesced")
    end
    return processed
end


State.featureUiSpecs = {
    spin = { field = "spinUiCache", tokens = { "SPIN", "WHEEL" } },
    obby = { field = "obbyUiCache", tokens = { "OBBY", "OBSTACLE", "PARKOUR", "COURSE" } },
    order = { field = "orderUiCache", tokens = { "ORDER", "TASK", "DELIVER" } },
    vendor = { field = "vendorUiCache", tokens = { "MERCHANT", "VENDOR" } },
}

State.featureUiEnabled = function(kind)
    if kind == "spin" then return Settings.spinReward end
    if kind == "obby" then return Settings.handleObstacleCourse end
    if kind == "order" then return Settings.completeTasks end
    if kind == "vendor" then return Settings.vendorAutoFree or State.vendorActive end
    return false
end

State.invalidateFeatureUiCache = function(kind)
    local spec = State.featureUiSpecs[kind]
    if spec then State[spec.field] = nil end
end

State.featureUiRootValid = function(root)
    if not (root and root.Parent and PlayerGui) then return false end
    local ok, valid = pcall(function() return root:IsDescendantOf(PlayerGui) end)
    return ok and valid
end

State.findFeatureUiRoot = function(kind)
    local spec = State.featureUiSpecs[kind]
    if not (spec and PlayerGui) then return nil end
    if kind == "spin" then
        -- The native rewards controller keeps this panel mounted even when the
        -- modal is closed. Prefer its verified structure instead of letting the
        -- generic capped scan stop on the unrelated left-nav Rewards button.
        local scanned = 0
        for _, screen in ipairs(PlayerGui:GetChildren()) do
            if screen:IsA("ScreenGui") and screen.Name ~= GUI_NAME and screen.Name ~= LEGACY_GUI_NAME then
                local rewards = screen:FindFirstChild("Rewards")
                local content = rewards and rewards:FindFirstChild("Content")
                local panel = content and content:FindFirstChild("Spin")
                scanned = scanned + 3
                if panel and panel:IsA("GuiObject")
                    and panel:FindFirstChildWhichIsA("GuiButton", true) then
                    if Settings.perfDiag then State.perfScan("spinUiRoot", scanned) end
                    return panel
                end
            end
        end
    end
    local best, bestScore, scanned = nil, 0, 0
    for _, screen in ipairs(PlayerGui:GetChildren()) do
        if screen:IsA("ScreenGui") and screen.Name ~= GUI_NAME and screen.Name ~= LEGACY_GUI_NAME then
            local score, panel = 0, nil
            local screenName = tostring(screen.Name):upper()
            for _, token in ipairs(spec.tokens) do
                if screenName:find(token, 1, true) then score = score + 100 end
            end
            local queue = {}
            for _, child in ipairs(screen:GetChildren()) do queue[#queue + 1] = { child, 1 } end
            while #queue > 0 and scanned < 180 do
                local rec = table.remove(queue, 1)
                local obj, depth = rec[1], rec[2]
                scanned = scanned + 1
                local evidence = tostring(obj.Name or ""):upper()
                if obj:IsA("TextLabel") or obj:IsA("TextButton") then
                    evidence = evidence .. " " .. tostring(obj.Text or ""):upper()
                end
                for _, token in ipairs(spec.tokens) do
                    if evidence:find(token, 1, true) then
                        score = score + (depth <= 2 and 30 or 12)
                        if not panel then
                            local candidate = obj:IsA("GuiObject") and obj.Parent or obj
                            if candidate and candidate:IsA("GuiObject") then panel = candidate end
                        end
                    end
                end
                if depth < 3 then
                    for _, child in ipairs(obj:GetChildren()) do queue[#queue + 1] = { child, depth + 1 } end
                end
            end
            if score > bestScore then best, bestScore = panel or screen, score end
        end
    end
    if Settings.perfDiag then State.perfScan(kind .. "UiRoot", scanned) end
    return bestScore > 0 and best or nil
end

getFeatureUiCache = function(kind, force)
    local spec = State.featureUiSpecs[kind]
    if not spec or State.closed or not State.featureUiEnabled(kind) then
        if spec then State[spec.field] = nil end
        return nil
    end
    local cache = State[spec.field]
    if cache and State.featureUiRootValid(cache.root) and not force then
        local live = 0
        for _, btn in ipairs(cache.buttons or {}) do if btn and btn.Parent then live = live + 1 end end
        if live > 0 or #(cache.labels or {}) > 0 then return cache end
    end
    if cache and not force and tick() - (cache.builtAt or 0) < 4 then return cache end
    local started = Settings.perfDiag and os.clock() or nil
    local root = cache and State.featureUiRootValid(cache.root) and cache.root or State.findFeatureUiRoot(kind)
    if not root then
        cache = { root = nil, buttons = {}, labels = {}, builtAt = tick(), scanned = 0 }
        State[spec.field] = cache
        return cache
    end
    local buttons, labels, stack, scanned = {}, {}, { root }, 0
    while #stack > 0 and scanned < 360 do
        local obj = table.remove(stack)
        scanned = scanned + 1
        if obj:IsA("TextButton") or obj:IsA("ImageButton") then buttons[#buttons + 1] = obj
        elseif obj:IsA("TextLabel") then labels[#labels + 1] = obj end
        for _, child in ipairs(obj:GetChildren()) do stack[#stack + 1] = child end
    end
    cache = { root = root, buttons = buttons, labels = labels, builtAt = tick(), scanned = scanned }
    State[spec.field] = cache
    if Settings.perfDiag then
        State.perfRecord(kind .. "UiScan", os.clock() - started)
        State.perfScan(kind .. "Ui:" .. tostring(root.Name), scanned)
    end
    return cache
end


local function clickButton(btn)
    local getCons = getconnections or get_signal_cons
    if not (btn and btn.Parent and getCons) then
        return false
    end
    for _, signalName in ipairs({ "MouseButton1Click", "Activated", "MouseButton1Down" }) do
        local ok, signal = pcall(function()
            return btn[signalName]
        end)
        if ok and signal then
            local fired = false
            local okConnections, connections = pcall(getCons, signal)
            if not okConnections or type(connections) ~= "table" then connections = {} end
            for _, cn in ipairs(connections) do
                local firedOk = pcall(function()
                    cn:Fire()
                end)
                fired = fired or firedOk
            end
            if fired then return true end
        end
    end
    return false
end

local function compactButtonText(btn)
    local text = ""
    if not btn then
        return text
    end
    if btn:IsA("TextButton") then
        text = btn.Text or ""
    end
    if text == "" or #text <= 8 then
        local stack, scanned = btn:GetChildren(), 0
        while #stack > 0 and scanned < 24 do
            local child = table.remove(stack)
            scanned = scanned + 1
            if child:IsA("TextLabel") or child:IsA("TextButton") then
                text = text .. " " .. (child.Text or "")
            end
            local kids = child:GetChildren()
            for i = 1, #kids do
                stack[#stack + 1] = kids[i]
            end
        end
    end
    return text:upper():gsub("%s", "")
end

local function orderValue(order)
    local value = 0
    for name, reward in pairs(order.Rewards or order.rewards or {}) do
        local kind, amount = name, reward
        if type(reward) == "table" then
            kind = reward.Type or reward.type or reward.Currency or reward.currency
                or reward.Id or reward.id or reward.Name or reward.name or name
            amount = reward.Amount or reward.amount or reward.Count or reward.count
                or reward.Quantity or reward.quantity or reward.Value or reward.value
        end
        amount = tonumber(amount)
        if amount then
            local key = tostring(kind):lower()
            if key == "gems" or key == "gem" then
                value = value + amount * 500
            elseif key == "energy" then
                value = value + amount * 25
            elseif key == "coins" or key == "coin" or key == "gold" then
                value = value + amount
            else
                value = value + amount
            end
        end
    end
    return value
end

State.orderRequirementFields = {
    "Items", "items", "Requirements", "requirements", "RequiredItems",
    "requiredItems", "OrderItems", "orderItems", "Needs", "needs",
    "Requests", "requests",
}

State.orderRequirements = function(order)
    local totals, parsed = {}, false
    if type(order) == "table" then
        local seenBuckets = {}
        for _, field in ipairs(State.orderRequirementFields) do
            local bucket = order[field]
            if type(bucket) == "table" and not seenBuckets[bucket] then
                seenBuckets[bucket] = true
                local bucketTotals, bucketParsed = {}, false
                for key, req in pairs(bucket) do
                    local id, count
                    if type(req) == "table" then
                        id = req.Id or req.id or req.ItemId or req.itemId
                            or req.Item or req.item or req.Name or req.name
                        count = req.Count or req.count or req.Quantity or req.quantity
                            or req.Amount or req.amount or 1
                    elseif type(key) == "string" then
                        id, count = key, req
                    end
                    if id ~= nil then
                        id = tostring(id)
                        bucketTotals[id] = (bucketTotals[id] or 0)
                            + math.max(0, tonumber(count) or 1)
                        bucketParsed = true
                    end
                end
                -- Requirement field names are schema aliases, not additive
                -- buckets. Use the first concrete schema so mirrored
                -- Items/Requirements tables cannot double demand.
                if bucketParsed then
                    totals, parsed = bucketTotals, true
                    break
                end
            end
        end
    end
    local requirements = {}
    for id, count in pairs(totals) do
        requirements[#requirements + 1] = { id = id, count = count }
    end
    table.sort(requirements, function(a, b) return a.id < b.id end)
    return requirements, parsed
end

State.orderHeldCounts = function()
    local counts, grid = {}, gridData()
    local slots = grid and grid.Slots
    if type(slots) == "table" then
        for _, item in pairs(slots) do
            if type(item) == "table" and item.Id and not item.Locked and not item.Hidden then
                local id = tostring(item.Id)
                counts[id] = (counts[id] or 0) + 1
            end
        end
    end
    return counts
end

State.invalidateOrderPlan = function()
    State.cachedOrderDemand = nil
    State.cachedOrderDemandFocus = nil
    State.cachedOrderStrategy = nil
    State.cachedSelectedOrders = nil
    State.cachedOrderAll = nil
    State.cachedOrderReservations = nil
    State.selectedOrders = {}
    State.lastOrderDemandBuild = 0
end

State.buildSelectedOrders = function(held)
    held = held or State.orderHeldCounts()
    local all, now = {}, tick()
    local previousMemory = type(State.orderMemory) == "table" and State.orderMemory or {}
    local nextMemory = {}
    for key, order in pairs(getOrders()) do
        if type(order) == "table" then
            local requirements, requirementsKnown = State.orderRequirements(order)
            local missing, requirementParts = {}, {}
            local requiredTotal, fulfilledTotal = 0, 0
            for _, req in ipairs(requirements) do
                local have = math.max(0, tonumber(held[req.id]) or 0)
                local need = math.max(0, tonumber(req.count) or 0)
                local miss = math.max(0, need - have)
                requiredTotal = requiredTotal + need
                fulfilledTotal = fulfilledTotal + math.min(need, have)
                requirementParts[#requirementParts + 1] = req.id .. "x" .. tostring(need)
                if miss > 0 then missing[req.id] = miss end
            end
            local id = tostring(order.Id or order.id or order.OrderId or order.orderId
                or order.CustomerId or order.customerId or key)
            local identity = table.concat({
                tostring(key), id, table.concat(requirementParts, ","),
            }, "|")
            local stateParts = {}
            for _, req in ipairs(requirements) do
                stateParts[#stateParts + 1] = req.id .. "=" .. tostring(missing[req.id] or 0)
            end
            local stateSignature = table.concat(stateParts, ",")
            local old = previousMemory[identity] or {}
            local stateChanged = old.stateSignature ~= stateSignature
            local proof = State.orderProducibleByIdentity
                and State.orderProducibleByIdentity[identity] or nil
            local blockedCycles = tonumber(old.blockedCycles) or 0
            if stateChanged or proof == true then
                blockedCycles = 0
            elseif proof == false and next(missing) ~= nil then
                blockedCycles = blockedCycles + 1
            end
            local completable = requirementsKnown and requiredTotal > 0 and next(missing) == nil
            local missingCount = 0
            for _, count in pairs(missing) do missingCount = missingCount + count end
            local memory = {
                stateSignature = stateSignature,
                lastProgressAt = stateChanged and now or (old.lastProgressAt or now),
                blockedCycles = blockedCycles,
                notSelectedCycles = tonumber(old.notSelectedCycles) or 0,
                readySince = completable and (old.readySince or now) or nil,
                lastSelectedAt = old.lastSelectedAt or now,
                lastSeenAt = now,
            }
            nextMemory[identity] = memory
            all[#all + 1] = {
                key = key,
                keyStr = tostring(key),
                id = id,
                identity = identity,
                order = order,
                rewardScore = orderValue(order),
                requirements = requirements,
                missing = missing,
                ready = completable,
                completable = completable,
                progress = requiredTotal > 0 and (fulfilledTotal / requiredTotal) or 0,
                requirementsKnown = requirementsKnown,
                reservedItems = {},
                lastProgressAt = memory.lastProgressAt,
                blockedCycles = memory.blockedCycles,
                missingCount = missingCount,
                nextActionProducible = completable and true or proof,
                readySince = memory.readySince,
            }
        end
    end
    local strategy = Settings.orderStrategy == "Reward" and "Reward" or "Balanced"
    table.sort(all, function(a, b)
        if strategy == "Reward" then
            if a.rewardScore ~= b.rewardScore then return a.rewardScore > b.rewardScore end
            if a.progress ~= b.progress then return a.progress > b.progress end
            return a.identity < b.identity
        end
        if a.completable ~= b.completable then return a.completable end
        -- Smart: an order nothing on the board can advance right now waits
        -- behind the producible ones instead of holding a focus slot.
        local aBlocked = a.nextActionProducible == false and (a.blockedCycles or 0) >= 2
        local bBlocked = b.nextActionProducible == false and (b.blockedCycles or 0) >= 2
        if aBlocked ~= bBlocked then return bBlocked end
        local aMemory, bMemory = nextMemory[a.identity], nextMemory[b.identity]
        local aOverdue = (aMemory.notSelectedCycles or 0) > 0 and now - (aMemory.lastSelectedAt or now) >= 15
        local bOverdue = (bMemory.notSelectedCycles or 0) > 0 and now - (bMemory.lastSelectedAt or now) >= 15
        if aOverdue ~= bOverdue then return aOverdue end
        if a.progress ~= b.progress then return a.progress > b.progress end
        if (a.missingCount or 0) ~= (b.missingCount or 0) then
            return (a.missingCount or 0) < (b.missingCount or 0)
        end
        if a.lastProgressAt ~= b.lastProgressAt then return a.lastProgressAt < b.lastProgressAt end
        if a.rewardScore ~= b.rewardScore then return a.rewardScore > b.rewardScore end
        return a.identity < b.identity
    end)
    local selected, demand, reservations = {}, {}, {}
    local remainingHeld = {}
    for id, count in pairs(held) do remainingHeld[id] = count end
    local focus = math.clamp(math.floor(tonumber(Settings.orderFocus) or 2), 1, 4)
    for rank, record in ipairs(all) do
        record.rank = rank
        if #selected < focus and record.requirementsKnown and #record.requirements > 0 then
            record.selectedRank = #selected + 1
            selected[#selected + 1] = record
            nextMemory[record.identity].notSelectedCycles = 0
            nextMemory[record.identity].lastSelectedAt = now
            local allocatedTotal, requiredTotal = 0, 0
            record.missing = {}
            for _, req in ipairs(record.requirements) do
                demand[req.id] = (demand[req.id] or 0) + req.count
                local allocation = math.min(tonumber(remainingHeld[req.id]) or 0, req.count)
                requiredTotal = requiredTotal + req.count
                allocatedTotal = allocatedTotal + allocation
                if req.count > allocation then record.missing[req.id] = req.count - allocation end
                if allocation > 0 then
                    record.reservedItems[req.id] = allocation
                    reservations[req.id] = (reservations[req.id] or 0) + allocation
                    remainingHeld[req.id] = (remainingHeld[req.id] or 0) - allocation
                end
            end
            record.progress = requiredTotal > 0 and allocatedTotal / requiredTotal or 0
            record.completable = record.requirementsKnown and requiredTotal > 0 and next(record.missing) == nil
            record.ready = record.completable
            if not record.completable then record.readySince = nil end
        else
            local memory = nextMemory[record.identity]
            memory.notSelectedCycles = math.min(1000, (memory.notSelectedCycles or 0) + 1)
        end
    end
    State.orderMemory = nextMemory
    State.cachedOrderReservations = reservations
    State.cachedOrderAll = all
    return selected, demand, all
end

State.selectedOrdersDiagnostic = function(selected)
    if not Settings.perfDiag then return end
    local parts = {}
    for _, record in ipairs(selected or {}) do
        local missing = {}
        for id, count in pairs(record.missing or {}) do
            missing[#missing + 1] = id .. "x" .. tostring(count)
        end
        table.sort(missing)
        parts[#parts + 1] = string.format("#%d id=%s score=%s missing=%s progress=%.2f",
            record.selectedRank or 0, tostring(record.id), tostring(record.rewardScore),
            #missing > 0 and table.concat(missing, ",") or "none", record.progress or 0)
    end
    local text = "[OrderMode] " .. (#parts > 0 and table.concat(parts, " | ") or "no-selected-orders")
    if text == State.selectedOrdersDiagLast or (State.selectedOrdersDiagCount or 0) >= 12 then return end
    State.selectedOrdersDiagLast = text
    State.selectedOrdersDiagCount = (State.selectedOrdersDiagCount or 0) + 1
    UI.log(text, "Orders", "DEBUG")
end

State.orderDemand = function()
    local selected, demand, all = State.buildSelectedOrders(State.orderHeldCounts())
    State.selectedOrders = selected
    State.cachedOrderAll = all
    State.selectedOrdersDiagnostic(selected)
    return demand, selected, all
end

State.cachedOrderDemandSnapshot = function()
    local now = tick()
    local focus = math.clamp(math.floor(tonumber(Settings.orderFocus) or 2), 1, 4)
    local strategy = Settings.orderStrategy == "Reward" and "Reward" or "Balanced"
    if State.cachedOrderDemand and State.cachedSelectedOrders
        and State.cachedOrderDemandFocus == focus
        and State.cachedOrderStrategy == strategy
        and now - (State.lastOrderDemandBuild or 0) < 2.5 then
        return State.cachedOrderDemand, State.cachedSelectedOrders, State.cachedOrderAll
    end
    State.lastOrderDemandBuild = now
    State.cachedOrderDemandFocus = focus
    State.cachedOrderStrategy = strategy
    local demand, selected, all = State.orderDemand()
    State.cachedOrderDemand = demand
    State.cachedSelectedOrders = selected
    State.cachedOrderAll = all
    return demand, selected, all
end

State.itemFamily = function(id)
    id = tostring(id or "")
    id = id:gsub("Generator%d+$", "")
    id = id:gsub("%d+$", "")
    return id
end

State.demandHasFamily = function(demand, family)
    if not family or family == "" then
        return false
    end
    for id in pairs(demand) do
        if State.itemFamily(id) == family then
            return true
        end
    end
    return false
end

State.poolCanHelpDemand = function(pool, demand)
    if type(pool) ~= "table" then
        return false
    end
    for _, entry in ipairs(pool) do
        local id = entry.Id or entry.id or entry[1]
        if id and (demand[tostring(id)]
            or State.demandHasFamily(demand, State.itemFamily(id))) then
            return true
        end
    end
    return false
end

-- Merge chains from the item config: child id -> ids that merge into it.
-- Rebuilt only when Data.Items itself is replaced.
State.mergeChainIndex = function()
    local items = Data.Items
    local cache = State.mergeChainCache
    if cache and cache.items == items then return cache end
    local parents = {}
    for id, def in pairs(items or {}) do
        if type(def) == "table" and def.MergesInto ~= nil then
            local child = tostring(def.MergesInto)
            local list = parents[child]
            if not list then list = {}; parents[child] = list end
            list[#list + 1] = tostring(id)
        end
    end
    cache = { items = items, parents = parents, ancestors = {} }
    State.mergeChainCache = cache
    return cache
end

-- Items that merge up into `id`, with their depth (1 = two of them make one
-- `id`, 2 = four of them, ...).
State.mergeAncestors = function(id)
    id = tostring(id)
    local cache = State.mergeChainIndex()
    local known = cache.ancestors[id]
    if known then return known end
    local result, frontier, seen = {}, { id }, { [id] = true }
    for depth = 1, 10 do
        local nextFrontier = {}
        for _, child in ipairs(frontier) do
            for _, parent in ipairs(cache.parents[child] or {}) do
                if not seen[parent] then
                    seen[parent] = true
                    result[parent] = depth
                    nextFrontier[#nextFrontier + 1] = parent
                end
            end
        end
        if #nextFrontier == 0 then break end
        frontier = nextFrontier
    end
    cache.ancestors[id] = result
    return result
end

-- How many `targetId` the given item counts can still become by merging
-- alone. Binary carrying is exact, so floor(sum of count / 2^depth) is the
-- true number of targets.
State.boardCoverage = function(targetId, counts)
    local total = 0
    for parent, depth in pairs(State.mergeAncestors(targetId)) do
        local n = counts[parent]
        if n and n > 0 then total = total + n / (2 ^ depth) end
    end
    return math.floor(total + 1e-9)
end

-- True when a producer pool can spawn a demanded item or anything that
-- merges up into one (exact chain, not a name guess).
State.poolFeedsDemand = function(pool, demandSet)
    if type(pool) ~= "table" or type(demandSet) ~= "table" or next(demandSet) == nil then return false end
    for _, entry in pairs(pool) do
        local poolId = type(entry) == "table"
            and (entry.Id or entry.id or entry.ItemId or entry.itemId or entry[1]) or entry
        if poolId ~= nil then
            poolId = tostring(poolId)
            if demandSet[poolId] then return true end
            for wanted in pairs(demandSet) do
                if State.mergeAncestors(wanted)[poolId] then return true end
            end
        end
    end
    return false
end

State.orderProducibilitySnapshot = function(selected, slots, queues, cooldowns, uses, emptySlots)
    local result, idCounts = {}, {}
    for _, item in pairs(slots or {}) do
        if type(item) == "table" and item.Id and not item.Hidden and not item.Locked then
            local id = tostring(item.Id)
            idCounts[id] = (idCounts[id] or 0) + 1
        end
    end
    local nowEpoch = os.time()
    local energy = getCurrency and getCurrency("Energy") or 0
    for _, record in ipairs(selected or {}) do
        if record.completable then
            result[record.identity] = true
        elseif not record.requirementsKnown then
            result[record.identity] = nil
        else
            local missing = record.missing or {}
            local producible = false
            -- A merge pair anywhere down a missing item's chain already
            -- advances the order.
            for wanted in pairs(missing) do
                for ancestor in pairs(State.mergeAncestors(wanted)) do
                    if (idCounts[ancestor] or 0) >= 2 then producible = true break end
                end
                if producible then break end
            end
            if not producible then
                for slot, item in pairs(slots or {}) do
                    if type(item) == "table" and item.Id and not item.Hidden and not item.Locked then
                        local id = tostring(item.Id)
                        local def = Data.Items[item.Id]
                        if type(def) == "table" then
                            local familyHelps = State.demandHasFamily(missing, State.itemFamily(id))
                            if def.MergesInto and (idCounts[id] or 0) >= 2 and familyHelps then
                                producible = true
                            end
                            local cooldown = cooldowns and (cooldowns[slot]
                                or cooldowns[tostring(slot)] or cooldowns[tonumber(slot)])
                            local ready = not cooldown or nowEpoch >= cooldown
                            local remainingUses = uses and (uses[slot]
                                or uses[tostring(slot)] or uses[tonumber(slot)])
                            if ready and (remainingUses == nil or remainingUses > 0) then
                                local tapCost = tonumber(def.OnTap and def.OnTap.EnergyCost) or 0
                                local canPay = tapCost <= 0 or tapCost <= energy
                                if canPay and type(def.OnTap) == "table"
                                    and (State.poolFeedsDemand(def.OnTap.Pool, missing)
                                        or State.poolCanHelpDemand(def.OnTap.Pool, missing))
                                    and (emptySlots or 0) > 0 then
                                    producible = true
                                end
                                local queue = queues and (queues[slot]
                                    or queues[tostring(slot)] or queues[tonumber(slot)])
                                if type(def.AutoGen) == "table" and type(queue) == "table"
                                    and next(queue) ~= nil and (emptySlots or 0) > 0
                                    and (State.poolFeedsDemand(def.AutoGen.Pool, missing)
                                        or State.poolCanHelpDemand(def.AutoGen.Pool, missing)) then
                                    producible = true
                                end
                            end
                        end
                    end
                    if producible then break end
                end
            end
            result[record.identity] = producible
        end
    end
    return result
end

State.normalizeResourceCurrency = function(value)
    local key = tostring(value or ""):lower():gsub("[^%w]", "")
    if key == "coin" or key == "coins" or key == "gold" then return "Coins" end
    if key == "energy" or key == "energies" then return "Energy" end
    if key == "gem" or key == "gems" or key == "diamond" or key == "diamonds" then return "Gems" end
    return value ~= nil and tostring(value) or nil
end

State.collectRewardCurrency = function(def)
    local onCollect = type(def) == "table" and def.OnCollect or nil
    local rewards = type(onCollect) == "table"
        and (onCollect.Rewards or onCollect.rewards or onCollect.Reward or onCollect.reward) or nil
    if type(rewards) ~= "table" then return nil end
    local found
    for key, reward in pairs(rewards) do
        if type(reward) == "table" then
            local kind = reward.Type or reward.type
            local currency = reward.Currency or reward.currency or reward.Id or reward.id
            if tostring(kind or ""):lower() == "currency" or currency ~= nil then
                currency = State.normalizeResourceCurrency(currency or key)
                if found and found ~= currency then return nil end
                found = currency
            end
        end
    end
    return found
end

State.resourceItemMeta = function(itemId, def, visiting)
    if itemId == nil then return nil end
    itemId = tostring(itemId)
    def = def or Data.Items[itemId]
    if type(def) ~= "table" or def.Wildcard or def.AutoGen
        or itemId:lower():find("generator", 1, true)
        or itemId:lower() == "bubble" then
        return nil
    end
    local cached = State.resourceFamilyCache[itemId]
    if cached and cached.def == def then return cached.meta or nil end
    visiting = visiting or {}
    if visiting[itemId] then return nil end
    visiting[itemId] = true

    local currency = State.collectRewardCurrency(def)
    local kind = currency and "resource" or nil
    local terminal = itemId
    local nextId = def.MergesInto and tostring(def.MergesInto) or nil
    local hops, seen, chainCurrency = 0, {}, nil
    while nextId and Data.Items[nextId] and not seen[nextId] and hops < 24 do
        seen[nextId] = true
        terminal = nextId
        local nextDef = Data.Items[nextId]
        local nextCurrency = State.collectRewardCurrency(nextDef)
        if nextCurrency then
            nextCurrency = State.normalizeResourceCurrency(nextCurrency)
            if chainCurrency and chainCurrency ~= nextCurrency then
                chainCurrency = nil
                break
            end
            chainCurrency = nextCurrency
        end
        nextId = nextDef and nextDef.MergesInto and tostring(nextDef.MergesInto) or nil
        hops = hops + 1
    end
    if not currency and chainCurrency then
        currency = chainCurrency
        kind = "resource"
    end

    if type(def.OnTap) == "table" and type(def.OnTap.Pool) == "table" then
        local poolCurrency, poolTerminal, entries = nil, nil, 0
        for _, entry in pairs(def.OnTap.Pool) do
            local targetId = type(entry) == "table"
                and (entry.Id or entry.id or entry.ItemId or entry.itemId or entry[1]) or nil
            if targetId ~= nil then
                entries = entries + 1
                local targetDef = Data.Items[tostring(targetId)]
                local targetMeta = targetDef
                    and State.resourceItemMeta(targetId, targetDef, visiting) or nil
                if not targetMeta or not targetMeta.currency then
                    poolCurrency = nil
                    entries = -1
                    break
                end
                if poolCurrency and poolCurrency ~= targetMeta.currency then
                    poolCurrency = nil
                    entries = -1
                    break
                end
                poolCurrency = targetMeta.currency
                poolTerminal = poolTerminal or targetMeta.terminal
            end
        end
        if entries > 0 and poolCurrency
            and (not currency
                or State.normalizeResourceCurrency(currency)
                    == State.normalizeResourceCurrency(poolCurrency)) then
            currency = poolCurrency
            terminal = poolTerminal or terminal
            kind = "container"
        end
    end

    -- Metadata is authoritative. The name fallback is only for a future item
    -- whose reward table is absent but whose resource family is explicit.
    if not currency then
        local name = tostring(def.Name or itemId)
        local low = name:lower()
        local resourceWord = low:find("coin", 1, true) and "Coins"
            or (low:find("energy", 1, true) and "Energy")
            or (low:find("gem", 1, true) and "Gems")
        local shapeWord = low:find("bag", 1, true) or low:find("pile", 1, true)
        if resourceWord and shapeWord then
            currency = resourceWord
            kind = type(def.OnTap) == "table" and "container" or "resource"
        end
    end

    local tap = def.OnTap
    if not currency and type(tap) == "table" and tap.Type == "spawn"
        and tap.DestroyOnEmpty == true and (tonumber(tap.MaxUses) or 0) > 0
        and type(tap.Pool) == "table" and next(tap.Pool) ~= nil then
        currency, kind = "Mixed", "container"
        -- Keep unrelated mixed containers in separate merge families.
        terminal = itemId
        local nextContainer, visitedContainers = def.MergesInto, {}
        while nextContainer and not visitedContainers[nextContainer] do
            visitedContainers[nextContainer] = true
            local nextDef = Data.Items[tostring(nextContainer)]
            if not nextDef then break end
            terminal = tostring(nextContainer)
            nextContainer = nextDef.MergesInto
        end
    end

    local meta
    if currency and (kind == "resource" or kind == "container") then
        local tier = tonumber(itemId:match("(%d+)$")) or 1
        meta = {
            id = itemId,
            currency = State.normalizeResourceCurrency(currency),
            family = State.normalizeResourceCurrency(currency) .. ":" .. tostring(terminal),
            terminal = terminal,
            tier = tier,
            kind = kind,
            mergeInto = def.MergesInto and tostring(def.MergesInto) or nil,
            collectable = type(def.OnCollect) == "table",
            tappable = type(def.OnTap) == "table",
        }
    end
    visiting[itemId] = nil
    State.resourceFamilyCache[itemId] = { def = def, meta = meta or false }
    return meta
end

State.shouldTapContainer = function(itemId, def)
    local meta = State.resourceItemMeta(itemId, def)
    if meta ~= nil then return meta.kind == "container" and meta.tappable == true end
    if not (def and def.OnTap) then return false end
    local id = tostring(itemId or "")
    return id:find("Chest", 1, true) ~= nil or id:find("Box", 1, true) ~= nil
        or id:find("Crate", 1, true) ~= nil or id:find("Case", 1, true) ~= nil
end

local automationPausedForUi

State.orderAttemptSignature = function(order, held) -- requirements + how many we hold + progress
    if type(order) ~= "table" then return nil end
    local parts = {}
    for _, field in ipairs({ "Items","items","Requirements","requirements","RequiredItems",
        "requiredItems","OrderItems","orderItems","Needs","needs","Requests","requests" }) do
        local bucket = order[field]
        if type(bucket) == "table" then
            for k, req in pairs(bucket) do
                local id, cnt
                if type(req) == "table" then
                    id  = req.Id or req.id or req.ItemId or req.itemId or req.Item or req.item or req.Name or req.name
                    cnt = req.Count or req.count or req.Quantity or req.quantity or req.Amount or req.amount or 1
                else
                    id, cnt = k, req
                end
                if id ~= nil then
                    parts[#parts+1] = tostring(id) .. "x" .. tostring(cnt) .. "@" .. tostring(held[tostring(id)] or 0)
                end
            end
        end
    end
    for _, f in ipairs({ "Served","served","Progress","progress","Submitted","submitted",
        "Delivered","delivered","Filled","filled" }) do
        if order[f] ~= nil then parts[#parts+1] = f .. "=" .. tostring(order[f]) end
    end
    table.sort(parts)
    return table.concat(parts, "|")
end

-- Tri-state: true only when every parsed requirement is covered, false when a
-- parsed requirement is missing, nil when the order schema is unknown.
State.orderIsFulfillable = function(order, held)
    if type(order) ~= "table" then return nil end
    local requirements, parsed = State.orderRequirements(order)
    if not parsed or #requirements == 0 then return nil end
    for _, requirement in ipairs(requirements) do
        if (held[requirement.id] or 0) < requirement.count then
            return false
        end
    end
    return true
end

-- Order Mode focuses production/merging demand only.
-- Completing already-fulfillable orders is intentionally not limited.
State.completeOrders = function()
    if not Settings.completeTasks then return end
    if automationPausedForUi and automationPausedForUi() then return end
    -- Ready orders are served at once. They used to wait out the paid-tap
    -- Energy window after every producer tap, so with fast merging they
    -- could wait for a long time while their items stayed reserved.

    local now = tick()

    local function clickOrderButtons(maxClicks)
        local orderCache = getFeatureUiCache and getFeatureUiCache("order") or nil
        local clicked = 0
        for _, btn in ipairs((orderCache and orderCache.buttons) or {}) do
            if clicked >= maxClicks then break end
            local compact = compactButtonText(btn)
            local isOrderBtn = compact == "GO"
                or compact == "CLAIM"
                or compact == "ACCEPT"
                or compact == "COMPLETE"
                or compact == "DELIVER"
                or compact == "DONE"
                or compact == "FINISH"
                or compact == "FULFILL"
                or compact == "COLLECT"
                or compact == "SUBMIT"
                or compact:find("^GO") ~= nil
                or compact:find("SERVE") ~= nil
                or compact:find("ORDER") ~= nil
                or compact:find("TASK") ~= nil
            if isOrderBtn and clickButton(btn) then
                clicked = clicked + 1
            end
        end
        return clicked
    end

    local _, selectedOrders, allRecords = State.cachedOrderDemandSnapshot()
    allRecords = allRecords or selectedOrders or {}
    local heldForPlan = State.orderHeldCounts()
    local serveRecords = {}
    for _, record in ipairs(allRecords) do
        if record.completable == true then serveRecords[#serveRecords + 1] = record end
    end
    local rewardStrategy = Settings.smartProcessing
        and Settings.orderStrategy == "Reward"
    if rewardStrategy then
        local selectedByIdentity = {}
        for _, record in ipairs(selectedOrders or {}) do
            selectedByIdentity[record.identity] = record
        end
        local function rewardCandidateAllowed(candidate)
            local candidateSelected = selectedByIdentity[candidate.identity]
            local conflictingHigher = {}
            for _, higher in ipairs(selectedOrders or {}) do
                if higher.identity ~= candidate.identity
                    and (not candidateSelected
                        or (higher.selectedRank or math.huge) < (candidateSelected.selectedRank or math.huge)) then
                    local conflict = false
                    for _, req in ipairs(candidate.requirements or {}) do
                        local after = (heldForPlan[req.id] or 0) - req.count
                        if after < ((higher.reservedItems and higher.reservedItems[req.id]) or 0) then
                            conflict = true
                            break
                        end
                    end
                    if conflict then conflictingHigher[#conflictingHigher + 1] = higher end
                end
            end
            if #conflictingHigher == 0 then return true end
            for _, higher in ipairs(conflictingHigher) do
                if higher.nextActionProducible ~= false
                    and (tonumber(higher.blockedCycles) or 0) < 2 then
                    return false
                end
            end
            return true
        end
        local filtered = {}
        for _, record in ipairs(serveRecords) do
            if rewardCandidateAllowed(record) then filtered[#filtered + 1] = record end
        end
        serveRecords = filtered
        table.sort(serveRecords, function(a, b)
            local aSelected = selectedByIdentity[a.identity] ~= nil
            local bSelected = selectedByIdentity[b.identity] ~= nil
            if aSelected ~= bSelected then return aSelected end
            if a.rank ~= b.rank then return a.rank < b.rank end
            return (a.readySince or now) < (b.readySince or now)
        end)
    else
        -- Balanced (and Smart OFF) serves every proven-ready order. Waiting age
        -- wins; reward is only a tie-break, so a ready 40 cannot be hidden by 60.
        table.sort(serveRecords, function(a, b)
            if (a.readySince or now) ~= (b.readySince or now) then
                return (a.readySince or now) < (b.readySince or now)
            end
            if a.rewardScore ~= b.rewardScore then return a.rewardScore > b.rewardScore end
            return a.identity < b.identity
        end)
    end
    local keys, recordsByKey = {}, {}
    for _, record in ipairs(serveRecords) do
        keys[#keys + 1] = record.key
        recordsByKey[tostring(record.key)] = record
    end
    if (State.orderServeStage or 0) == 1 and State.orderServeKey ~= nil then
        keys = { State.orderServeKey }
        State.orderServeCursor = 1
    end
    local keyCount = #keys

    if keyCount == 0 then
        State.orderServeCursor = 1
        if #allRecords > 0 then return end
        if now - (State.lastOrderUiFallbackScan or 0) >= 5.0 then
            State.lastOrderUiFallbackScan = now
            clickOrderButtons(2)
        end
        return
    end

    local orderSpeed = math.clamp(tonumber(Settings.orderSpeed) or 5, 1, 10)
    local batchDelay = orderSpeed >= 9 and 0.08 or (orderSpeed >= 7 and 0.12 or 0.25)
    -- One Serve/Complete step per pass. The replica mutation invalidates the
    -- selected top-N snapshot so the following pass recalculates ranking,
    -- missing items and completable state before another order action.
    local maxRemoteSteps = 1

    -- Remote: at high order speed, process a few Serve/Complete steps per cycle.
    if now - (State.lastOrderRemoteBatch or 0) >= batchDelay then
        State.lastOrderRemoteBatch = now
        local firedAny = false
        local sawStale = false

        local orders = getOrders()
        local held = State.orderHeldCounts()

        for _ = 1, maxRemoteSteps do
            if (State.orderServeCursor or 1) > keyCount then
                State.orderServeCursor = 1
            end

            local cursor = State.orderServeCursor or 1
            local key = keys[cursor]
            local numKey = tonumber(key)
            local keyStr = tostring(key)
            local fired, stale = false, false

            -- Only gate at the START of an order. Once Served, preserve that
            -- exact key through Complete even if the top-N ranking mutates.
            if (State.orderServeStage or 0) == 0 then
                if State.orderIsFulfillable(orders[key], held) ~= true then
                    stale = true
                else
                    local sig = State.orderAttemptSignature(orders[key], held)
                    local prev = State.orderAttemptSig and State.orderAttemptSig[keyStr]
                    if sig and sig ~= "" and prev and prev.sig == sig and (now - prev.at) < 3.0 then
                        stale = true
                    elseif sig and sig ~= "" then
                        State.orderAttemptSig = State.orderAttemptSig or {}
                        State.orderAttemptSig[keyStr] = { sig = sig, at = now }
                    end
                end
            elseif type(orders[key]) ~= "table" then
                stale = true
            end

            if stale then
                State.orderServeStage = 0
                State.orderServeKey = nil
                State.orderServeIdentity = nil
                State.orderServeCursor = (cursor % keyCount) + 1
            elseif (State.orderServeStage or 0) == 0 then
                fired = remoteCall("Orders", "Serve", numKey or keyStr, nil, "serve:" .. keyStr)
                    or fireReplica("Orders", "Serve", numKey or keyStr, nil, "Orders.Serve:" .. keyStr, 0.08)
                    or (numKey ~= nil and remoteCall("Order", "Serve", numKey, nil, "order:" .. keyStr))
                if fired then
                    UI.bumpActionCounter("served", 1)
                    State.orderServeStage = 1
                    State.orderServeKey = key
                    local record = recordsByKey[keyStr]
                    State.orderServeIdentity = record and record.identity or nil
                end
            else
                fired = remoteCall("Orders", "Complete", numKey or keyStr, nil, "complete:" .. keyStr)
                    or remoteCall("Order", "Complete", numKey or keyStr, nil, "ordercomplete:" .. keyStr)
                if fired then
                    local completedIdentity = State.orderServeIdentity
                    UI.bumpActionCounter("orders", 1)
                    State.orderServeStage = 0
                    State.orderServeKey = nil
                    State.orderServeIdentity = nil
                    State.orderServeCursor = (cursor % keyCount) + 1
                    if completedIdentity and State.orderMemory then
                        State.orderMemory[completedIdentity] = nil
                    end
                end
            end

            firedAny = firedAny or fired
            sawStale = sawStale or stale

            if not fired and not stale and orderSpeed < 8 then
                break
            end
        end

        if firedAny then
            State.lastOrderRemoteSuccess = now
            State.invalidateOrderPlan("served")
            return
        end

        -- Nothing fired only because orders were unfulfillable/deduped this batch:
        -- skip the UI fallback and its incremental PlayerGui walk.
        if sawStale then
            return
        end
    end

    -- UI fallback: only if no remote success in 4s, throttled at 5s
    if now - (State.lastOrderRemoteSuccess or 0) < 4.0 then return end
    if now - (State.lastOrderUiFallbackScan or 0) < 5.0 then return end
    State.lastOrderUiFallbackScan = now
    clickOrderButtons(2)
end

-- (Bubble Break helpers relocated just above processGrid so they can use the shared
--  gridPressureCanSend / gridDupAllow limiters. See breakBubbleSlot / breakExistingBubbles.)

State.countEmpty = function(slots)
    local n = 0
    for i = 1, Data.GridSize do
        if not slots[tostring(i)] then
            n = n + 1
        end
    end
    return n
end

automationPausedForUi = function()
    -- Drag freezes renderers only; game automation remains active. Text input is
    -- still the sole global pause so editing a value cannot trigger side effects.
    local focusedBox = nil
    pcall(function()
        focusedBox = Services.UserInputService:GetFocusedTextBox()
    end)

    return focusedBox ~= nil
end

-- Lightweight grid-remote pressure limiter, used by BOTH the main grid send path
-- and the EventMergeGrid send path. Each side now has its OWN per-window budget
-- ("main" = grid+bubbles, "event" = EventMergeGrid) so the main grid can never
-- starve the event inbox (and vice versa); a light global cap on top still stops
-- the two from dumping too many remotes into the same short window (the cause of
-- visual grid stutter). Does NOT touch remoteCall() or throttle non-grid remotes.
local function gridPressureCanSend(source, maxPerWindow, windowSeconds, commit)
    local now = tick()
    local win = windowSeconds or 0.26
    local store = State.gridPressure
    if not store then
        store = {}
        State.gridPressure = store
    end
    local key = "main"
    if source == "event" then
        key = "event"
    end
    local rec = store[key]
    if not rec then
        rec = { at = 0, count = 0 }
        store[key] = rec
    end
    if now - rec.at > win then
        rec.at = now
        rec.count = 0
    end
    -- Global window shared by both sources (anti same-frame remote spike).
    if now - (State.gridRemoteWindowAt or 0) > win then
        State.gridRemoteWindowAt = now
        State.gridRemoteWindowCount = 0
    end
    local busy = performanceBusy()
    local cap = maxPerWindow or 5
    if busy then cap = math.min(cap, 3) end
    local globalCap = busy and 5 or 8
    if rec.count >= cap then
        return false, math.max(0, (rec.at + win) - now)
    end
    if (State.gridRemoteWindowCount or 0) >= globalCap then
        return false, math.max(0, ((State.gridRemoteWindowAt or now) + win) - now)
    end
    if commit == false then
        return true, 0
    end
    rec.count = rec.count + 1
    State.gridRemoteWindowCount = (State.gridRemoteWindowCount or 0) + 1
    State.lastAnyGridRemoteAt = now
    return true, 0
end

local GRID_FRAME_CPU_BUDGET = 0.003

local function gridFrameAcquire(owner)
    local frame = Perf.frameId or 0
    if Perf.gridWorkFrame ~= frame then
        Perf.gridWorkFrame = frame
        Perf.gridWorkOwner = nil
        Perf.gridWorkCpu = 0
    end
    if Perf.gridWorkOwner ~= nil or (Perf.gridWorkCpu or 0) >= GRID_FRAME_CPU_BUDGET then
        return nil
    end
    Perf.gridWorkOwner = owner
    return { owner = owner, frame = frame, started = os.clock() }
end

local function gridFrameRelease(token)
    if not token or Perf.gridWorkFrame ~= token.frame then return end
    Perf.gridWorkCpu = (Perf.gridWorkCpu or 0) + math.max(0, os.clock() - token.started)
    if Perf.gridWorkOwner == token.owner then Perf.gridWorkOwner = nil end
end

local function gridRemoteFrameAvailable(owner)
    local frame = Perf.frameId or 0
    if Perf.gridRemoteFrame ~= frame then
        Perf.gridRemoteFrame = frame
        Perf.gridRemoteOwner = nil
    end
    return Perf.gridRemoteOwner == nil
end

local function gridRemoteFrameCommit(owner)
    local frame = Perf.frameId or 0
    if Perf.gridRemoteFrame ~= frame then
        Perf.gridRemoteFrame = frame
        Perf.gridRemoteOwner = nil
    end
    if Perf.gridRemoteOwner == nil then Perf.gridRemoteOwner = owner end
end

-- Skip an identical grid action repeated within 0.25s (anti-hammer). `store` is a
-- small sig->time map kept tiny by occasional pruning. Never blocks once the
-- slot/item signature changes.
local function gridDupAllow(store, sig)
    if not sig or type(store) ~= "table" then return true end
    local now = tick()
    local prev = store[sig]
    if prev and (now - prev) < 0.25 then
        return false
    end
    store[sig] = now
    store.n = (store.n or 0) + 1
    if store.n > 64 then
        store.n = 0
        for _, k in ipairs(State.keySnapshot(store)) do
            local t = store[k]
            if k ~= "n" and (now - t) >= 0.25 then
                store[k] = nil
            end
        end
    end
    return true
end

-- Unchanged stale actions get one retry, then escalating backoff; a new
-- signature resets the guard immediately.
local function staleActionAllow(key, sig)
    local store = State.staleActionGuard
    if not store then
        store = {}
        State.staleActionGuard = store
    end
    local now = tick()
    local rec = store[key]
    if not rec or rec.sig ~= sig then
        store[key] = { sig = sig, firstAt = now, retried = false, suppressUntil = 0, fails = 0 }
        return true
    end
    if now < (rec.suppressUntil or 0) then
        return false
    end
    if not rec.retried then
        if now - (rec.firstAt or now) >= 1.2 then
            rec.retried = true
            rec.fails = (rec.fails or 0) + 1
            rec.suppressUntil = now + math.min(120, 5.0 * (2 ^ math.min(rec.fails - 1, 5)))
            return true
        end
        return false
    end
    -- Suppression elapsed with the signature STILL unchanged: open a fresh attempt
    -- window, keeping the fail count so the next suppression doubles again.
    rec.firstAt = now
    rec.retried = false
    rec.suppressUntil = 0
    return true
end

-- Bubble Break -- lightweight & non-aggressive, so that with ONLY "Auto Break
-- Bubbles" ON (normal Auto Merge OFF) FPS stays stable:
--   * NO unconditional primer Tap (a Tap is tried only AFTER a BreakBubble fails,
--     the slot is still a real bubble, a per-slot primer cooldown allows it, and we
--     are not performanceBusy()),
--   * shares the grid pressure window (gridPressureCanSend) and anti-hammer dedupe
--     (gridDupAllow),
--   * per-slot signature cooldown (>=1.8s) and a 5s suppression after a failed
--     primer+break, so the same slot is never hammered,
--   * yields after every remote send,
--   * stops the cycle the moment the pressure window is full,
--   * reads ONLY replicated grid slots -- never scans UI or the workspace.
local function isBubbleSlot(item)
    return item and not item.Hidden and (item.Id == "Bubble" or item.Bubble ~= nil)
end

-- Returns (ok, pressureBlocked); pressureBlocked tells the caller to stop the cycle.
local function breakBubbleSlot(slot, item)
    local slotStr = tostring(slot)
    local now = tick()
    local store = State.bubbleGuard
    if not store then store = {}; State.bubbleGuard = store end

    -- Per-slot signature: changes (and resets the record) if the slot's item changes.
    local bsig = item and (tostring(item.Id) .. ":" .. tostring(item.Bubble ~= nil)
        .. ":" .. tostring(item.Locked and true or false)) or "?"
    local rec = store[slotStr]
    if rec and rec.sig ~= bsig then rec = nil; store[slotStr] = nil end
    if rec then
        if now < (rec.suppressUntil or 0) then return false, false end
        if now - (rec.at or 0) < 1.8 then return false, false end   -- per-slot cooldown
    end

    -- Respect the shared grid pressure window; if it is full, stop the cycle.
    if not gridPressureCanSend("bubble", 5, 0.26) then
        return false, true
    end
    -- Anti-hammer dedupe on the bubble signature (shared store).
    if not gridDupAllow(State.lastGridActionSig, "BreakBubble:" .. slotStr .. ":" .. bsig) then
        return false, false
    end

    rec = rec or {}
    rec.sig = bsig
    rec.at = now
    store[slotStr] = rec

    -- Primary: BreakBubble with NO primer Tap.
    local ok = fireReplica("MergeGrid", "BreakBubble", slotStr, nil, "ReplicaBreakBubble:" .. slotStr, 0.08)
    if not ok then
        ok = fireEvent(Data.Events.BreakBubble, "BreakBubble:" .. slotStr, 0.12, slotStr)
    end
    if not ok then
        ok = remoteCall("MergeGrid", "BreakBubble", slotStr)
    end
    State.perfYield()   -- yield after the remote send; excluded from CPU telemetry
    if not runIsCurrent() then return false, false end

    if ok then
        UI.bumpActionCounter("bubble", 1)
        return true, false
    end

    -- BreakBubble failed: only NOW try a single primer Tap, and only when not busy,
    -- the slot is still a real bubble, and a per-slot primer cooldown allows it.
    if not performanceBusy() and isBubbleSlot(item) and (now - (rec.primerAt or 0) >= 1.8) then
        if not gridPressureCanSend("bubble", 5, 0.26) then
            rec.suppressUntil = now + 5.0
            return false, true
        end
        rec.primerAt = now
        fireReplica("MergeGrid", "Tap", slotStr, nil, "ReplicaTapBubble:" .. slotStr, 0.08)
        State.perfYield()   -- yield after the primer
        if not runIsCurrent() then return false, false end
        local ok2 = fireReplica("MergeGrid", "BreakBubble", slotStr, nil, "ReplicaBreakBubble:" .. slotStr, 0.08)
        State.perfYield()   -- yield after the retry
        if not runIsCurrent() then return false, false end
        if ok2 then
            UI.bumpActionCounter("bubble", 1)
            return true, false
        end
    end

    -- Primer+break failed (or busy): suppress this slot for 5s so it is never hammered.
    rec.suppressUntil = now + 5.0
    return false, false
end

-- Break real bubbles gradually. `limit` caps sends per call; performanceBusy() forces
-- at most ONE remote then exits. Locked slots are ignored unless explicitly requested.
local function breakExistingBubbles(slots, limit, includeLockedFallback)
    local found, sent = 0, 0
    if not slots then
        local grid = gridData()
        slots = grid and grid.Slots or {}
    end
    local busy = performanceBusy()
    local cap = busy and 1 or (limit or 1)
    for slot, item in pairs(slots) do
        if sent >= cap then break end
        if isBubbleSlot(item) or (includeLockedFallback and item and not item.Hidden and item.Locked) then
            found = found + 1
            local ok, pressureBlocked = breakBubbleSlot(slot, item)
            if ok then
                sent = sent + 1
                if busy then break end   -- busy: one remote max, then exit
            end
            if pressureBlocked then break end
        end
    end
    return found, sent
end

-- True only when Energy is an actually-readable currency value (mirrors the buckets
-- getCurrency reads). Distinguishes a real "0/1 Energy" from "Energy unknown" so the
-- stuck-at-1 guard never engages on missing data.
local function energyKnownValue()
    local d = gameData()
    if type(d) ~= "table" then return false end
    for _, key in ipairs({ "Currencies", "Currency", "Wallet", "Resources", "Stats" }) do
        local bucket = d[key]
        if normNumber(caseValue(bucket, "Energy")) ~= nil then
            return true
        end
    end
    return false
end

-- PURE predicate, paid Tap/TapAutoGen gate ONLY. Free taps (cost<=0) and unknown energy
-- always pass so they are never blocked. A paid tap is allowed whenever we can afford it
-- (energy >= cost): never assume the server refuses the final energy point, otherwise the
-- visible Energy gets stuck at 1. The per-slot no-op suppression lives in sendTap and
-- still stops repeated fire if the server really ignores a tap.
local function energyActionAllowed(cost, energyKnown, energy)
    cost = tonumber(cost) or 0
    if cost <= 0 then return true end          -- free tap: always allowed
    if not energyKnown then return true end    -- unknown energy: guard never engages
    return (tonumber(energy) or 0) >= cost     -- block ONLY when we cannot afford it
end

-- Capped diagnostic for skipped paid taps.
local function energyGuardDiag(text)
    if not Settings.perfDiag then return end
    if type(text) ~= "string" or text == "" then return end
    if text == State.energyGuardDiagLast then return end
    if (State.energyGuardDiagCount or 0) >= 8 then return end
    State.energyGuardDiagLast = text
    State.energyGuardDiagCount = (State.energyGuardDiagCount or 0) + 1
    UI.log(text, "Energy", "DEBUG")
end

-- Capped, on-change Energy Burst diagnostic, emitted only when orderFocus >= 2
-- (max 12 distinct lines/session, no remotes). Explains why a multi-order burst
-- fired fewer paid taps than the configured Order Mode width.
-- example: [OrderFocus] focus=3 candidates=2 fired=1 reason=pressure-budget
local function orderFocusDiag(focus, candidateCount, fired, reason)
    if not Settings.perfDiag then return end
    local text = string.format("[OrderFocus] focus=%s candidates=%s fired=%s reason=%s",
        tostring(focus), tostring(candidateCount), tostring(fired), tostring(reason))
    if text == State.orderFocusDiagLast then return end
    if (State.orderFocusDiagCount or 0) >= 12 then return end
    State.orderFocusDiagLast = text
    State.orderFocusDiagCount = (State.orderFocusDiagCount or 0) + 1
    UI.log(text, "Energy", "DEBUG")
end

-- Live status of the merge worker for the Auto page ("what is it doing / why
-- is it waiting"). Written as plain data; the 1 s UI clock renders it.
State.setGridStatus = function(text)
    State.gridStatusText = text
end

-- Self-heal for "merge stopped for no reason": when Auto Merge has sent
-- nothing for a while, drop every short-lived guard that could still be
-- holding cells or actions (in-flight merges, duplicate filters, bag/inbox
-- confirmations, paid-tap no-op memory, a stale character owner). These are
-- caches only; the next pass rebuilds them from the live replica.
State.gridStallWatchdog = function()
    local now = tick()
    if State.characterCFrameOwner then
        State.cframeOwnerSeenAt = State.cframeOwnerSeenAt or now
        if now - State.cframeOwnerSeenAt > 8 then
            State.characterCFrameOwner = nil
            State.cframeOwnerSeenAt = nil
        end
    else
        State.cframeOwnerSeenAt = nil
    end
    local lastSend = State.gridLastSendAt or State.bootedAt or now
    if now - lastSend < 10 or now - (State.gridLastHealAt or 0) < 10 then return false end
    State.gridLastHealAt = now
    State.gridMergeInFlight = {}
    State.lastGridActionSig = {}
    State.paidTapNoopGuard = {}
    State.phantomEnergyHold, State.phantomEnergyMark = nil, nil
    State.phantomEnergySlots, State.phantomEnergyCount = nil, 0
    State.gridBagPending = nil
    State.gridBagFailedStates, State.gridBagFailedOrder = {}, {}
    State.staleActionGuard = {}
    State.inboxClaim, State.inboxClaimMisses, State.inboxClaimHoldUntil = nil, 0, nil
    State.gridEnergyBusyUntil = nil
    State.eventMergeYieldToMain = false
    if Settings.perfDiag then UI.log("[Grid] watchdog: stale guards cleared", "Grid", "DEBUG") end
    return true
end

-- Paid taps wait for the replicated Energy between sends (shorter windows let
-- a tap go out on a stale Energy value and get refused at the last point).
State.paidTapWindow = function()
    return 0.25
end

-- Smart keeps this much Energy for order producers while orders still miss
-- items; generic paid taps never spend below it.
State.SMART_ENERGY_RESERVE = 4

local function processGrid()
    State.gridStallWatchdog()
    -- A pickup step just moved/restored the HRP: skip this cycle so the grid
    -- remote burst never overlaps the teleport frame (anti stutter/visual desync).
    if State.characterCFrameOwner
        or (State.lastPickupTeleportAt and tick() - State.lastPickupTeleportAt < 0.05) then
        return "deferred"
    end
    local gridCycleStart = os.clock()
    local gridWorkToken = nil
    if automationPausedForUi() then
        State.setGridStatus("Paused while typing")
        return
    end

    local function finishCycle()
        if gridWorkToken then
            gridFrameRelease(gridWorkToken)
            gridWorkToken = nil
        end
    end

    local grid = gridData()
    if not grid then
        finishCycle()
        return
    end

    -- Idle gate: with Auto Merge AND Auto Inbox both off this function has no
    -- work below -- skip the slot/group/demand table builds (they were computed
    -- every cycle just to fall through to the toggle check), so an idle script
    -- stops producing per-cycle garbage for nothing.
    if not Settings.processGrid and not Settings.claimInbox then
        State.setGridStatus("Off")
        return
    end

    -- Event mutation wakes get first use of the shared heavy-work frame. Also
    -- avoid building the normal-grid candidates when this frame or pressure
    -- window cannot dispatch anything.
    local eventStepDue = State.eventFrameStepQueued
        and tick() >= (State.eventFrameStepAt or math.huge)
    -- "deferred": nothing was sent, the grid worker retries on the next frame
    -- instead of losing a whole merge interval. A busy event board can no
    -- longer starve the normal grid: after 0.35 s of deferral one pass goes.
    if Settings.mergeEvent and not State.eventMergeYieldToMain
        and (State.eventGridBusy or State.eventWakeQueued
            or State.eventWakePending or eventStepDue) then
        State.gridEventDeferSince = State.gridEventDeferSince or tick()
        if tick() - State.gridEventDeferSince < 0.35 then
            return "deferred"
        end
    end
    State.gridEventDeferSince = nil
    if not gridRemoteFrameAvailable("main") or not gridPressureCanSend("grid", 5, 0.26, false) then
        return "deferred"
    end
    gridWorkToken = gridFrameAcquire("main")
    if not gridWorkToken then return "deferred" end

    local slots = grid.Slots or {}
    local queues = grid.Queues or {}
    local cooldowns = grid.Cooldowns or {}
    local uses = grid.Uses or {}
    -- Demand/smart structures only matter to the Auto Merge paths; the
    -- inbox-only mode (Auto Merge off) never reads them.
    local smart = Settings.processGrid and Settings.smartProcessing or false
    local demand = {}
    local selectedOrders = {}

    if smart then
        demand, selectedOrders = State.cachedOrderDemandSnapshot()
    end

    local empty = State.countEmpty(slots)
    -- Inbox claim state. One InboxRetrieve is in flight at a time and it is
    -- confirmed as soon as the replicated inbox shrinks. An unconfirmed claim is
    -- retried after a short window (the old stale guard waited 1.2 s and then
    -- backed off 5 -> 120 s, which is what left entries sitting in the inbox).
    local inboxCount = 0
    if type(grid.Inbox) == "table" then
        for _, entry in pairs(grid.Inbox) do
            local entryType = type(entry)
            if (entryType == "number" and entry > 0) or (entryType == "string" and entry ~= "")
                or (entryType == "table" and next(entry) ~= nil) then
                inboxCount = inboxCount + 1
            end
        end
    end
    do
        local claim = State.inboxClaim
        if inboxCount == 0 or (claim and inboxCount < claim.count) then
            State.inboxClaim, State.inboxClaimMisses, State.inboxClaimHoldUntil = nil, 0, nil
        elseif claim and tick() >= claim.retryAt then
            State.inboxClaim = nil
            State.inboxClaimMisses = math.min(8, (State.inboxClaimMisses or 0) + 1)
        end
    end
    -- Real inbox entries own the free cells they need; producers only get the
    -- cells beyond that. After three unconfirmed claims in a row (the server
    -- keeps refusing) the reservation is released so production never stalls.
    local inboxHoldsSpace = Settings.claimInbox and inboxCount > 0 and empty > 0
        and (State.inboxClaimMisses or 0) < 3 and empty <= inboxCount + 1
    local groups = {}
    local resourceSlots = {}
    local itemIdToSlots = {}    -- slot index keyed by tostring(itemId) for reservedSlots
    local wildcards = {}        -- wildcard item slots
    local wildcardCandidates = {} -- potential wildcard-merge targets (filtered by reservedSlots later)

    for slot, item in pairs(slots) do
        if item then
            if not item.Hidden then
                local def = Data.Items[item.Id]
                local idStr = tostring(item.Id)
                if def then
                    local resourceMeta = State.resourceItemMeta(item.Id, def)
                    if resourceMeta and not item.Locked then
                        resourceSlots[#resourceSlots + 1] = {
                            slot = slot,
                            item = item,
                            def = def,
                            meta = resourceMeta,
                        }
                    end
                    if def.MergesInto and not resourceMeta then
                        local g = groups[item.Id]
                        if not g then
                            g = { free = {}, locked = {} }
                            groups[item.Id] = g
                        end
                        if item.Locked then
                            g.locked[#g.locked + 1] = slot
                        else
                            g.free[#g.free + 1] = slot
                        end
                    end
                    if not item.Locked then
                        if smart then
                            local lst = itemIdToSlots[idStr]
                            if not lst then
                                lst = {}
                                itemIdToSlots[idStr] = lst
                            end
                            lst[#lst + 1] = slot
                        end
                        if def.Wildcard then
                            wildcards[#wildcards + 1] = slot
                        elseif not resourceMeta and def.MergesInto and not def.OnTap and not def.AutoGen
                            and not idStr:find("Generator", 1, true) then
                            wildcardCandidates[#wildcardCandidates + 1] = slot
                        end
                    end
                end
            end
        end
    end
    if smart then
        -- Producibility proof for every order (not only the focused ones), so
        -- an order nothing on the board can advance stops holding a focus slot.
        local allOrders = State.cachedOrderAll
        State.orderProducibleByIdentity = State.orderProducibilitySnapshot(
            (type(allOrders) == "table" and #allOrders > 0) and allOrders or selectedOrders,
            slots, queues, cooldowns, uses, empty)
    end

    -- Pre-built demand-family set for O(1) lookups instead of per-item O(demand) scans
    local demandFamilies = {}
    if smart and next(demand) ~= nil then
        for id in pairs(demand) do
            demandFamilies[State.itemFamily(id)] = true
        end
    end

    -- Fast demand check: uses pre-built demandFamilies instead of scanning demand keys per call
    local function fastCanHelpDemand(itemId, def)
        if next(demand) == nil then return false end
        local idStr = tostring(itemId)
        if demand[idStr] then return true end
        if demandFamilies[State.itemFamily(idStr)] then return true end
        if def and def.OnTap
            and State.poolCanHelpDemand(def.OnTap.Pool, demand) then return true end
        if def and def.AutoGen
            and State.poolCanHelpDemand(def.AutoGen.Pool, demand) then return true end
        return false
    end

    local function orderTargetForCandidate(itemId, def)
        if not smart or #selectedOrders == 0 then return nil, nil end
        local nowTick = tick()
        local cursor = math.clamp(math.floor(tonumber(State.orderProductionCursor) or 1),
            1, math.max(1, #selectedOrders))
        local best, bestScore, bestDistance
        for index, record in ipairs(selectedOrders) do
            local missing = record.missing or {}
            local helps = missing[tostring(itemId)] ~= nil
                or State.demandHasFamily(missing, State.itemFamily(itemId))
                or (def and def.OnTap
                    and State.poolCanHelpDemand(def.OnTap.Pool, missing))
                or (def and def.AutoGen
                    and State.poolCanHelpDemand(def.AutoGen.Pool, missing))
            if helps then
                local lastAction = State.orderLastActionAt[record.identity or record.id]
                local ageBoost = lastAction and math.min(2, math.max(0, nowTick - lastAction) / 15) or 2
                local score = (tonumber(record.progress) or 0) * 2 + ageBoost
                local distance = (index - cursor) % #selectedOrders
                if not best or score > bestScore
                    or (score == bestScore and distance < bestDistance) then
                    best, bestScore, bestDistance = record, score, distance
                end
            end
        end
        return best, bestScore
    end

    local function noteOrderAction(record, action, detail)
        if not record then return end
        State.orderLastActionAt[record.identity or record.id] = tick()
        if record.identity and State.orderMemory and State.orderMemory[record.identity] then
            State.orderMemory[record.identity].blockedCycles = 0
        end
        State.orderProductionCursor = (tonumber(record.selectedRank) or 1) % math.max(1, #selectedOrders) + 1
        if Settings.perfDiag then
            local text = string.format("[OrderMode] action=%s id=%s rank=%s detail=%s",
                tostring(action), tostring(record.id), tostring(record.selectedRank), tostring(detail or ""))
            if text ~= State.orderActionDiagLast and (State.orderActionDiagCount or 0) < 16 then
                State.orderActionDiagLast = text
                State.orderActionDiagCount = (State.orderActionDiagCount or 0) + 1
                UI.log(text, "Orders", "DEBUG")
            end
        end
    end

    -- The shared frame arbiter allows one real Grid/Event Remote per process step.
    -- `budget` is therefore a boolean work token, not a per-cycle burst size.
    local budget = 1

    local now = os.time()
    local energy = getCurrency("Energy")
    local energyKnown = energyKnownValue()
    -- Phantom-energy release: ANY movement of the replicated value means we are
    -- reading something real again. The ghost value (classic stuck "1" after a
    -- double-predicted pickup) only ever clears through a real energy event,
    -- which is exactly this change.
    if State.phantomEnergyHold and (energy ~= State.phantomEnergyHold
        or tick() >= (State.phantomEnergyUntil or 0)) then
        State.phantomEnergyHold = nil
        State.phantomEnergyMark = nil
        State.phantomEnergySlots = nil
        State.phantomEnergyCount = 0
    end
    -- Merges already sent whose result the replica has not shown yet. Their
    -- cells are skipped until either one changes (or ~1 s passes), so a slow
    -- replica can neither re-send the same pair nor idle a cycle that another
    -- pair could use. The replica rewrites one cell table per change (verified
    -- live), so the table identity also catches a cell emptied and refilled
    -- with the same item between two cycles.
    local inFlight = State.gridMergeInFlight
    if not inFlight then
        inFlight = {}
        State.gridMergeInFlight = inFlight
    end
    local function cellSignature(slot)
        local item = slots[slot] or slots[tostring(slot)] or slots[tonumber(slot)]
        if type(item) ~= "table" then return "empty" end
        return tostring(item.Id) .. "|" .. tostring(item.Locked == true) .. "|"
            .. tostring(item.Hidden == true) .. "|" .. tostring(item)
    end
    local function cellInFlight(slot)
        local key = tostring(slot)
        local record = inFlight[key]
        if not record then return false end
        if tick() >= record.untilAt or cellSignature(key) ~= record.sig then
            inFlight[key] = nil
            return false
        end
        return true
    end

    local function send(action, a, b, suffix, cost)
        if automationPausedForUi() then
            budget = 0
            return false
        end

        if budget <= 0 then
            return false
        end

        -- Check pressure and frame ownership without consuming either budget.
        -- Both are committed only after a real Remote was sent.
        if not gridPressureCanSend("grid", 5, 0.26, false)
            or not gridRemoteFrameAvailable("main") then
            budget = 0
            return false
        end

        -- Anti-hammer: skip an identical action on the same slot/item within 0.25s.
        local sig = action .. ":" .. tostring(a) .. ":" .. tostring(b)
        local aNumber = tonumber(a)
        local ia = a ~= nil and (slots[a] or slots[tostring(a)]
            or (aNumber and slots[aNumber])) or nil
        if ia then sig = sig .. ":" .. tostring(ia.Id) end
        local bNumber = tonumber(b)
        local ib = b ~= nil and (slots[b] or slots[tostring(b)]
            or (bNumber and slots[bNumber])) or nil
        if ib then sig = sig .. ":" .. tostring(ib.Id) end
        local revision = grid.ActionSeq or grid.actionSeq or grid.ServerSeq or grid.serverSeq
        if revision ~= nil then sig = sig .. ":revision=" .. tostring(revision) end
        if not gridDupAllow(State.lastGridActionSig, sig) then
            return false
        end

        if remoteCall("MergeGrid", action, a, b, suffix) then
            gridPressureCanSend("grid", 5, 0.26, true)
            gridRemoteFrameCommit("main")
            State.gridRemoteSerial = (State.gridRemoteSerial or 0) + 1
            State.gridLastSendAt = tick()
            -- The frame commit makes every later send in this processGrid call
            -- ineligible; stop walking candidate lists after the real Remote.
            budget = 0

            -- Aggregated telemetry only (no per-remote log lines).
            if action == "Merge" then
                UI.bumpActionCounter("merge", 1)
                State.setGridStatus("Merging")
                local untilAt = tick() + 1.0
                if a ~= nil then inFlight[tostring(a)] = { sig = cellSignature(a), untilAt = untilAt } end
                if b ~= nil then inFlight[tostring(b)] = { sig = cellSignature(b), untilAt = untilAt } end
                State.sharedMergeTurn = "event"
                State.eventMergeYieldToMain = false
                if Settings.mergeEvent and State.requestEventGridWake then
                    State.requestEventGridWake("shared-merge-turn")
                end
            elseif action == "Tap" or action == "TapAutoGen" then
                UI.bumpActionCounter("tap", 1)
                State.setGridStatus("Producing")
            elseif action == "Collect" then
                UI.bumpActionCounter("collect", 1)
                State.setGridStatus("Collecting")
            elseif action == "InboxRetrieve" then
                UI.bumpActionCounter("inbox", 1)
                State.setGridStatus("Opening inbox")
            end

            if cost and cost > 0 then
                energy = math.max(0, energy - cost)
            end

            return true
        end

        return false
    end
    -- Free taps bypass paid-energy and repeated-signature guards.
    local function sendTap(action, slot, cost, burstMode)
        cost = tonumber(cost) or 0
        if cost <= 0 then
            return send(action, slot, nil, nil, cost)
        end

        -- Paid bursts share one replica-sync window; free taps ignore it.
        if not burstMode and State.gridEnergyBusyUntil and tick() < State.gridEnergyBusyUntil then
            return false
        end

        -- PHANTOM-ENERGY HOLD: the displayed value is frozen and the server has
        -- already ignored paid taps on 3+ DISTINCT slots at exactly this value.
        -- That combination is a client-side ghost (stuck "1" after a
        -- double-predicted pickup), not spendable energy: no paid tap fires
        -- until the replicated value actually moves (release in processGrid).
        if State.phantomEnergyHold and energyKnown and energy == State.phantomEnergyHold then
            return false
        end

        -- Never fire a paid tap we cannot afford (energy < cost). The last energy
        -- point IS spendable: energy can drain normally down to 0.
        if not energyActionAllowed(cost, energyKnown, energy) then
            if Settings.perfDiag and energyKnown then
                energyGuardDiag(string.format(
                    "[EnergyGuard] skipped paid %s slot=%s cost=%s energy=%s reason=insufficient-energy",
                    tostring(action), tostring(slot), tostring(cost), tostring(energy)))
            end
            return false
        end

        local ia = slot and (slots[slot] or slots[tostring(slot)] or slots[tonumber(slot)])
        local itemId = ia and tostring(ia.Id) or "nil"
        local sig = action .. ":" .. tostring(slot) .. ":" .. itemId .. ":" .. tostring(energy)
        local guard = State.paidTapNoopGuard
        if not guard then guard = {}; State.paidTapNoopGuard = guard end
        local slotKey = tostring(slot)
        local rec = guard[slotKey]
        if ia == nil then
            guard[slotKey] = nil                 -- slot empty: drop stale record
        elseif rec then
            if rec.sig == sig then
                -- Unchanged action/item/energy proves a repeated no-op.
                if tick() < (rec.suppressUntil or 0) then
                    if Settings.perfDiag then
                        energyGuardDiag(string.format(
                            "[EnergyGuard] suppressed repeated paid %s slot=%s sig=%s",
                            tostring(action), tostring(slot), sig))
                    end
                    -- Phantom detector: count DISTINCT slots whose paid tap was a
                    -- no-op while the energy value stayed exactly the same. Three
                    -- of them cannot be coincidence (a real spend would have moved
                    -- the value and reset the mark): engage the hold.
                    if tick() - (rec.sentAt or tick()) < 2.0 then return false end
                    if State.phantomEnergyMark ~= energy then
                        State.phantomEnergyMark = energy
                        State.phantomEnergySlots = {}
                        State.phantomEnergyCount = 0
                    end
                    local phSlots = State.phantomEnergySlots
                    if phSlots and not phSlots[slotKey] then
                        phSlots[slotKey] = true
                        State.phantomEnergyCount = (State.phantomEnergyCount or 0) + 1
                        if State.phantomEnergyCount >= 3 and State.phantomEnergyHold ~= energy then
                            State.phantomEnergyHold = energy
                            State.phantomEnergyUntil = tick() + 15
                            if Settings.perfDiag then
                                energyGuardDiag(string.format(
                                    "[EnergyGuard] phantom energy: value %s frozen across %d slots -- paid taps backed off for 15s or currency mutation",
                                    tostring(energy), State.phantomEnergyCount))
                            end
                        end
                    end
                    return false
                end
            else
                guard[slotKey] = nil             -- item/Energy/action changed: reset record
            end
        end

        if send(action, slot, nil, nil, cost) then
            -- Record the fire. If the identical signature recurs next cycle (Energy did
            -- not move) it is treated as a no-op and suppressed for a few seconds.
            guard[slotKey] = { sig = sig, sentAt = tick(), suppressUntil = tick() + 4.0 }
            -- One paid spend per sync window: let the replicated state land first.
            -- In burstMode the caller sets the window once after the whole burst.
            if not burstMode then
                State.gridEnergyBusyUntil = tick() + State.paidTapWindow()
            end
            return true
        end
        return false
    end
    local function retrieveInbox()
        if not Settings.claimInbox or inboxCount <= 0 or empty <= 0 or State.inboxClaim then
            return false
        end
        if State.inboxClaimHoldUntil and tick() < State.inboxClaimHoldUntil then return false end
        if send("InboxRetrieve", nil, nil, "inbox") then
            local sentAt = tick()
            State.inboxClaim = { count = inboxCount, at = sentAt, retryAt = sentAt + 0.6 }
            -- Three misses in a row: keep trying, but only every 3 s.
            State.inboxClaimHoldUntil = (State.inboxClaimMisses or 0) >= 3 and (sentAt + 3) or nil
            return true
        end
        return false
    end
    local reservedSlots = {}
    local reservedCount = 0
    if smart and next(demand) ~= nil then
        local protectedDemand = Settings.orderStrategy == "Reward"
            and State.cachedOrderReservations or demand
        for wantedId, needed in pairs(protectedDemand or {}) do
            local candidates = itemIdToSlots[tostring(wantedId)]
            if candidates and #candidates > 0 then
                if #candidates > 1 then
                    table.sort(candidates, function(a, b)
                        return (tonumber(a) or 0) < (tonumber(b) or 0)
                    end)
                end
                local cap = math.min(tonumber(needed) or 0, #candidates)
                for i = 1, cap do
                    if not reservedSlots[candidates[i]] then reservedCount = reservedCount + 1 end
                    reservedSlots[candidates[i]] = true
                end
            end
        end
    end

    local hasDemand = smart and next(demand) ~= nil
    local missingDemand = {}
    if hasDemand then
        for id, needed in pairs(demand) do
            local have = itemIdToSlots[tostring(id)]
            local miss = (tonumber(needed) or 0) - (have and #have or 0)
            if miss > 0 then missingDemand[tostring(id)] = miss end
        end
    end
    local hasMissing = next(missingDemand) ~= nil

    -- Smart coverage: how much of each missing order item the unreserved
    -- material already on the board can become through merges alone (two of
    -- one tier make one of the next). Only the uncovered remainder needs new
    -- production, so Smart stops feeding a chain the merges will finish.
    local uncoveredDemand = {}
    if hasMissing then
        local unitCounts = {}
        for idStr, list in pairs(itemIdToSlots) do
            local n = 0
            for _, slot in ipairs(list) do
                if not reservedSlots[slot] then n = n + 1 end
            end
            unitCounts[idStr] = n
        end
        for id, miss in pairs(missingDemand) do
            local covered = State.boardCoverage(id, unitCounts)
            if covered < miss then uncoveredDemand[id] = miss - covered end
        end
    end
    local hasUncovered = next(uncoveredDemand) ~= nil
    State.gridFocusText = smart and (hasDemand
        and string.format("%d order%s - %d kept%s", #selectedOrders, #selectedOrders == 1 and "" or "s",
            reservedCount, hasMissing and (hasUncovered and "" or " - merging up") or " - ready")
        or "No orders") or "Normal mode"

    local function slotTableValue(tbl, slot)
        if type(tbl) ~= "table" then return nil end
        return tbl[slot] or tbl[tostring(slot)] or tbl[tonumber(slot)]
    end

    local function bagSlotSignature(slot)
        local item = slotTableValue(slots, slot)
        if type(item) ~= "table" then return "empty" end
        local queue = slotTableValue(queues, slot)
        local queueParts = {}
        if type(queue) == "table" then
            for index, value in pairs(queue) do
                if #queueParts < 12 then
                    local queuedId = type(value) == "table"
                        and (value.Id or value.id or value.ItemId or value.itemId) or value
                    queueParts[#queueParts + 1] = tostring(index) .. "=" .. tostring(queuedId)
                end
            end
            table.sort(queueParts)
        end
        return table.concat({
            tostring(item.Id), tostring(item.Hidden == true), tostring(item.Locked == true),
            tostring(slotTableValue(uses, slot)), table.concat(queueParts, ","),
        }, "|")
    end

    local function armBagPending(action, source, destination, meta, stateKey)
        State.gridBagPending = {
            action = action,
            source = source,
            destination = destination,
            family = meta and meta.family,
            currency = meta and meta.currency,
            beforeSource = bagSlotSignature(source),
            beforeDestination = destination and bagSlotSignature(destination) or nil,
            beforeCurrency = meta and meta.currency and getCurrency(meta.currency) or nil,
            beforeEmpty = State.countEmpty(slots),
            beforeActionSeq = tonumber(grid.ActionSeq),
            attempts = 1,
            deadline = tick() + 1.25,
            stateKey = stateKey,
        }
    end

    local function bagPendingConfirmed(pending)
        local sourceAfter = bagSlotSignature(pending.source)
        local destinationAfter = pending.destination and bagSlotSignature(pending.destination) or nil
        if pending.action == "Merge" then
            return sourceAfter ~= pending.beforeSource
                and destinationAfter ~= pending.beforeDestination
        end
        if pending.action == "Tap" then
            return sourceAfter ~= pending.beforeSource
                or State.countEmpty(slots)
                    < (pending.beforeEmpty or State.countEmpty(slots))
        end
        if pending.action == "Collect" then
            local currencyAfter = pending.currency and getCurrency(pending.currency) or nil
            return sourceAfter ~= pending.beforeSource
                or (pending.beforeCurrency ~= nil and currencyAfter ~= pending.beforeCurrency)
        end
        return false
    end

    local function retryBagPending(pending)
        local sourceItem = slotTableValue(slots, pending.source)
        local sourceDef = type(sourceItem) == "table" and Data.Items[sourceItem.Id] or nil
        local sourceMeta = sourceDef
            and State.resourceItemMeta(sourceItem.Id, sourceDef) or nil
        if not sourceMeta or sourceItem.Hidden or sourceItem.Locked
            or sourceMeta.family ~= pending.family then return false end
        if pending.action == "Merge" then
            local destinationItem = slotTableValue(slots, pending.destination)
            if type(destinationItem) ~= "table" or destinationItem.Hidden or destinationItem.Locked
                or tostring(destinationItem.Id) ~= tostring(sourceItem.Id)
                or not sourceDef.MergesInto then return false end
        elseif pending.action == "Tap" then
            if not sourceMeta.tappable or type(sourceDef.OnTap) ~= "table" then return false end
        elseif pending.action == "Collect" then
            if not sourceMeta.collectable or type(sourceDef.OnCollect) ~= "table" then return false end
        end
        if send(pending.action, pending.source, pending.destination,
            "bag-retry:" .. tostring(pending.stateKey)) then
            pending.attempts = 2
            pending.deadline = tick() + 1.25
            pending.beforeSource = bagSlotSignature(pending.source)
            pending.beforeDestination = pending.destination
                and bagSlotSignature(pending.destination) or nil
            pending.beforeCurrency = pending.currency and getCurrency(pending.currency) or nil
            pending.beforeEmpty = State.countEmpty(slots)
            pending.beforeActionSeq = tonumber(grid.ActionSeq)
            return true
        end
        return false
    end

    local function handleBagPending()
        local pending = State.gridBagPending
        if not pending then return false end
        if bagPendingConfirmed(pending) then
            State.gridBagPending = nil
            State.resourceFamilyCache = State.resourceFamilyCache or {}
            return false
        end
        if tick() < (pending.deadline or 0) then return true end
        if (tonumber(pending.attempts) or 1) < 2 and retryBagPending(pending) then
            return true
        end
        local failed = State.gridBagFailedStates
        if not failed then failed = {}; State.gridBagFailedStates = failed end
        local order = State.gridBagFailedOrder
        if not order then order = {}; State.gridBagFailedOrder = order end
        if not failed[pending.stateKey] then
            failed[pending.stateKey] = true
            order[#order + 1] = pending.stateKey
            if #order > 64 then
                local oldest = table.remove(order, 1)
                failed[oldest] = nil
            end
        end
        State.gridBagPending = nil
        return false
    end

    -- mergesOnly: bag merges only (merge phase). A bag action still waiting
    -- for its replica confirmation holds every further bag action.
    local function processResourcePhase(mergesOnly)
        if #resourceSlots == 0 or budget <= 0 or State.gridBagPending then return false end
        local mergeGroups, familyHasProducer, readyProducers = {}, {}, {}
        for _, record in ipairs(resourceSlots) do
            local slot, item, def, meta = record.slot, record.item, record.def, record.meta
            if not reservedSlots[slot] then
                if meta.mergeInto then
                    local group = mergeGroups[tostring(item.Id)]
                    if not group then
                        group = { meta = meta, records = {} }
                        mergeGroups[tostring(item.Id)] = group
                    end
                    group.records[#group.records + 1] = record
                end
                if meta.kind == "container" and type(def.OnTap) == "table" then
                    local queue = slotTableValue(queues, slot)
                    local remainingUses = slotTableValue(uses, slot)
                    local cooldown = slotTableValue(cooldowns, slot)
                    local ready = not cooldown or now >= cooldown
                    local hasQueue = type(queue) == "table" and next(queue) ~= nil
                    local hasUses = not def.OnTap.MaxUses or remainingUses == nil or remainingUses > 0
                    if ready and hasQueue and hasUses and empty > 0 then
                        readyProducers[slot] = true
                        familyHasProducer[meta.family] = true
                    end
                end
            end
        end

        local mergeChoices = {}
        for id, group in pairs(mergeGroups) do
            if #group.records >= 2 then
                table.sort(group.records, function(a, b)
                    return tostring(a.slot) < tostring(b.slot)
                end)
                for index = 1, #group.records - 1, 2 do
                    mergeChoices[#mergeChoices + 1] = {
                        id = id,
                        meta = group.meta,
                        source = group.records[index].slot,
                        destination = group.records[index + 1].slot,
                    }
                end
            end
        end
        table.sort(mergeChoices, function(a, b)
            local aEnergy = energyKnown and energy <= 0 and a.meta.currency == "Energy"
            local bEnergy = energyKnown and energy <= 0 and b.meta.currency == "Energy"
            if aEnergy ~= bEnergy then return aEnergy end
            if a.meta.family ~= b.meta.family then return a.meta.family < b.meta.family end
            if a.meta.tier ~= b.meta.tier then return a.meta.tier < b.meta.tier end
            return tostring(a.source) < tostring(b.source)
        end)
        local mergeableFamilies = {}
        for _, mergeChoice in ipairs(mergeChoices) do
            mergeableFamilies[mergeChoice.meta.family] = true
            local stateKey = table.concat({ "Merge", tostring(mergeChoice.source),
                tostring(mergeChoice.destination), bagSlotSignature(mergeChoice.source),
                bagSlotSignature(mergeChoice.destination) }, ":")
            if not (State.gridBagFailedStates and State.gridBagFailedStates[stateKey]) then
                if send("Merge", mergeChoice.source, mergeChoice.destination,
                    "bag:" .. tostring(mergeChoice.id)) then
                    armBagPending("Merge", mergeChoice.source, mergeChoice.destination,
                        mergeChoice.meta, stateKey)
                    State.gridBagTurn = false
                    return true
                end
                -- A transport/pressure failure is not permission to Tap or
                -- Collect a family that still has a real merge pair.
                return false
            end
        end
        if mergesOnly then return false end

        local tapChoices = {}
        for _, record in ipairs(resourceSlots) do
            local slot, def, meta = record.slot, record.def, record.meta
            if not inboxHoldsSpace and not reservedSlots[slot] and not mergeableFamilies[meta.family]
                and meta.kind == "container"
                and readyProducers[slot] then
                tapChoices[#tapChoices + 1] = record
            end
        end
        table.sort(tapChoices, function(a, b)
            local aEnergy = energyKnown and energy <= 0 and a.meta.currency == "Energy"
            local bEnergy = energyKnown and energy <= 0 and b.meta.currency == "Energy"
            if aEnergy ~= bEnergy then return aEnergy end
            if a.meta.family ~= b.meta.family then return a.meta.family < b.meta.family end
            return tostring(a.slot) < tostring(b.slot)
        end)
        for _, tapChoice in ipairs(tapChoices) do
            local stateKey = table.concat({ "Tap", tostring(tapChoice.slot),
                bagSlotSignature(tapChoice.slot) }, ":")
            if not (State.gridBagFailedStates and State.gridBagFailedStates[stateKey])
                and sendTap("Tap", tapChoice.slot,
                    tonumber(tapChoice.def.OnTap.EnergyCost) or 0) then
                armBagPending("Tap", tapChoice.slot, nil, tapChoice.meta, stateKey)
                State.gridBagTurn = false
                return true
            end
        end

        local collectChoices = {}
        for _, record in ipairs(resourceSlots) do
            local slot, meta = record.slot, record.meta
            if not reservedSlots[slot] and not mergeableFamilies[meta.family]
                and meta.kind == "resource" and meta.collectable
                and (not meta.mergeInto or not familyHasProducer[meta.family]) then
                collectChoices[#collectChoices + 1] = record
            end
        end
        table.sort(collectChoices, function(a, b)
            local aEnergy = energyKnown and energy <= 0 and a.meta.currency == "Energy"
            local bEnergy = energyKnown and energy <= 0 and b.meta.currency == "Energy"
            if aEnergy ~= bEnergy then return aEnergy end
            if a.meta.family ~= b.meta.family then return a.meta.family < b.meta.family end
            if a.meta.tier ~= b.meta.tier then return a.meta.tier > b.meta.tier end
            return tostring(a.slot) < tostring(b.slot)
        end)
        for _, collectChoice in ipairs(collectChoices) do
            local stateKey = table.concat({ "Collect", tostring(collectChoice.slot),
                bagSlotSignature(collectChoice.slot) }, ":")
            if not (State.gridBagFailedStates and State.gridBagFailedStates[stateKey])
                and send("Collect", collectChoice.slot, nil, "bag:" .. collectChoice.meta.family) then
                armBagPending("Collect", collectChoice.slot, nil, collectChoice.meta, stateKey)
                State.gridBagTurn = false
                return true
            end
        end
        return false
    end

    -- Filter wildcard sources/targets after reservations are known. With active
    -- order demand, a Joker can only advance a demanded item/family.
    local wildcardSources = {}
    for _, slot in ipairs(wildcards) do
        if not reservedSlots[slot] then wildcardSources[#wildcardSources + 1] = slot end
    end
    local wildcardTargets = {}
    for _, slot in ipairs(wildcardCandidates) do
        local item = slots[slot] or slots[tostring(slot)]
        local def = item and Data.Items[item.Id]
        if not reservedSlots[slot]
            and (not hasDemand or (item and fastCanHelpDemand(item.Id, def))) then
            wildcardTargets[#wildcardTargets + 1] = slot
        end
    end

    -- A pending resource-bag action only holds further bag actions (checked in
    -- processResourcePhase): merges, inbox and producers keep running while its
    -- replica confirmation is in flight. Only its own re-send ends the cycle.
    handleBagPending()
    if budget <= 0 then
        finishCycle()
        return
    end

    if not Settings.processGrid then
        if retrieveInbox() then
            finishCycle()
            return
        end
        State.setGridStatus(inboxCount > 0 and "Inbox only" or "Off")
        finishCycle()
        return
    end

    if Settings.processGrid then
        if not State.eventMergeYieldToMain and Settings.clearBubbles
            and not (State.gridEnergyBusyUntil and tick() < State.gridEnergyBusyUntil) then
            if tick() - (State.lastBubbleGridScan or 0) >= 1.0 then
                State.lastBubbleGridScan = tick()
                local frameBefore = Perf.frameId
                local _, bubbleSent = breakExistingBubbles(slots, performanceBusy() and 1 or 2)
                -- End the cycle only when a bubble Remote went out (or the attempt
                -- yielded): an unbreakable bubble no longer eats a cycle per second.
                if (tonumber(bubbleSent) or 0) > 0 or Perf.frameId ~= frameBefore then
                    if (tonumber(bubbleSent) or 0) > 0 then
                        State.gridLastSendAt = tick()
                        State.setGridStatus("Breaking bubbles")
                    end
                    finishCycle()
                    return
                end
            end
        end
        -- 1) Inbox first: a real entry is claimed as soon as the board has room.
        if not State.eventMergeYieldToMain and retrieveInbox() then
            State.gridBagTurn = true
            finishCycle()
            return
        end

        -- 2) MERGE EVERYTHING FIRST: every available pair on the board (normal
        --    families, resource bags, wildcards) is merged before any producer
        --    is tapped; taps only refill a board with nothing left to merge.
        --    Smart mode still keeps the copies reserved for the focused orders,
        --    and merges that directly make a missing order item go first.
        local mergeOrder = {}
        for groupId in pairs(groups) do
            local target, targetScore = orderTargetForCandidate(groupId, Data.Items[groupId])
            local groupDef = Data.Items[groupId]
            local result = groupDef and groupDef.MergesInto and tostring(groupDef.MergesInto) or nil
            local priority = 3
            if smart then
                if result and missingDemand[result] then
                    priority = 0
                elseif demand[tostring(groupId)] ~= nil then
                    priority = 1
                elseif demandFamilies[State.itemFamily(groupId)] then
                    priority = 2
                end
            end
            mergeOrder[#mergeOrder + 1] = {
                id = groupId,
                priority = priority,
                orderTarget = target,
                orderScore = targetScore or -math.huge,
            }
        end
        table.sort(mergeOrder, function(a, b)
            if a.priority ~= b.priority then return a.priority < b.priority end
            if a.orderScore ~= b.orderScore then return a.orderScore > b.orderScore end
            return tostring(a.id) < tostring(b.id)
        end)

        local merged = false
        for _, mergeRecord in ipairs(mergeOrder) do
            if budget <= 0 then break end
            local id = mergeRecord.id
            local group = groups[id]
            local list = {}
            if group and group.free then
                for _, slot in ipairs(group.free) do
                    if not reservedSlots[slot] and not cellInFlight(slot) then
                        list[#list + 1] = slot
                    end
                end
            end
            local lockedTargets = {}
            if group and group.locked then
                for _, slot in ipairs(group.locked) do
                    if not cellInFlight(slot) then lockedTargets[#lockedTargets + 1] = slot end
                end
            end
            local i = 1
            while list and i < #list and budget > 0 do
                if send("Merge", list[i], list[i + 1], list[i] .. ":" .. list[i + 1]) then
                    State.sessionMerges = State.sessionMerges + 1
                    merged = true
                    noteOrderAction(mergeRecord.orderTarget, "Merge", tostring(id))
                end
                i = i + 2
            end
            if list and i == #list and #lockedTargets > 0 and budget > 0 then
                if send("Merge", list[i], lockedTargets[1], list[i] .. ":" .. lockedTargets[1]) then
                    State.sessionMerges = State.sessionMerges + 1
                    merged = true
                    noteOrderAction(mergeRecord.orderTarget, "Merge", tostring(id))
                end
            end
        end

        -- Resource bags (coins / energy / gems chains) merge in the same phase.
        if not merged and budget > 0 and processResourcePhase(true) then
            finishCycle()
            return
        end

        if not merged then
            local wi = 1
            local ti = 1

            while wi <= #wildcardSources and ti <= #wildcardTargets and budget > 0 do
                local source, target = wildcardSources[wi], wildcardTargets[ti]
                if cellInFlight(source) then
                    wi = wi + 1
                elseif cellInFlight(target) then
                    ti = ti + 1
                else
                    if send("Merge", source, target, source .. ":" .. target) then
                        State.sessionMerges = State.sessionMerges + 1
                        merged = true
                    end
                    wi = wi + 1
                    ti = ti + 1
                end
            end
        end

        if merged then
            State.gridBagTurn = true
            finishCycle()
            return
        end
        if State.eventMergeYieldToMain then
            State.sharedMergeTurn = "event"
            State.eventMergeYieldToMain = false
            if Settings.mergeEvent and State.requestEventGridWake then
                State.requestEventGridWake("shared-merge-no-main-candidate")
            end
            State.setGridStatus("Event board turn")
            finishCycle()
            return
        end

        -- 3) Resource containers / bags get their fair turn before refilling.
        if State.gridBagTurn or (energyKnown and energy <= 0) then
            if processResourcePhase() then
                finishCycle()
                return
            end
            State.gridBagTurn = false
        end

        -- 4) PRODUCERS, reached only when nothing is left to merge. One list
        -- for free and paid producers (one action per slot: queue-based
        -- TapAutoGen when ready, otherwise Tap), ranked:
        --   tier 1  feeds a missing order item the board cannot already make
        --           by merging (chain-aware coverage, Smart only)
        --   tier 2  helps current orders in general (family / pool match)
        --   tier 3  generic production
        -- Normal mode: everything is tier 3. Smart mode never stalls: with no
        -- tier-1 producer available it keeps the board productive with tier
        -- 2/3 producers, but keeps free cells (and a little Energy) for the
        -- order producers while orders still miss items.
        local paidWindowOpen = not (State.gridEnergyBusyUntil and tick() < State.gridEnergyBusyUntil)
        local phantomLocked = State.phantomEnergyHold and energy == State.phantomEnergyHold
        local producers = {}
        local sawProducer, sawCooling, sawNoEnergy = false, false, false
        for slot, item in pairs(slots) do
            if item and not item.Hidden and not item.Locked and not reservedSlots[slot] then
                local def = Data.Items[item.Id]
                local resourceMeta = def and State.resourceItemMeta(item.Id, def) or nil
                if def and not resourceMeta and (def.OnTap or def.AutoGen) then
                    sawProducer = true
                    local cooling = cooldowns[slot] and now < cooldowns[slot]
                    local queue = queues[slot]
                    local hasQueue = type(queue) == "table" and #queue > 0
                    local tapCost = tonumber(def.OnTap and def.OnTap.EnergyCost) or 0
                    local action
                    if def.AutoGen and hasQueue and empty > 1 and not inboxHoldsSpace and not cooling then
                        action = "TapAutoGen"
                    elseif def.OnTap and not cooling then
                        local usesLeft = not (def.OnTap.MaxUses and uses[slot] ~= nil and (uses[slot] or 1) <= 0)
                        local spawn = def.OnTap.Type == "spawn"
                        local spaceOk = not spawn or (hasQueue and empty > 1 and not inboxHoldsSpace)
                        if usesLeft and spaceOk then action = "Tap" end
                    end
                    if cooling then sawCooling = true end
                    if action then
                        -- Same rule as before: a paid tap needs a readable,
                        -- sufficient Energy value (unknown Energy reads as 0).
                        local affordable = tapCost <= 0 or (not phantomLocked and energy >= tapCost)
                        if not affordable then sawNoEnergy = true end
                        if affordable and (tapCost <= 0 or paidWindowOpen) then
                            local tier = 3
                            if smart and hasMissing then
                                local pools = {}
                                if def.OnTap and def.OnTap.Pool then pools[#pools + 1] = def.OnTap.Pool end
                                if def.AutoGen and def.AutoGen.Pool then pools[#pools + 1] = def.AutoGen.Pool end
                                for _, pool in ipairs(pools) do
                                    if hasUncovered and (State.poolFeedsDemand(pool, uncoveredDemand)
                                        or State.poolCanHelpDemand(pool, uncoveredDemand)) then
                                        tier = 1
                                        break
                                    end
                                end
                                if tier > 1 and fastCanHelpDemand(item.Id, def) then tier = 2 end
                            elseif smart and hasDemand and fastCanHelpDemand(item.Id, def) then
                                tier = 2
                            end
                            local orderTarget, orderScore = orderTargetForCandidate(item.Id, def)
                            producers[#producers + 1] = {
                                slot = slot,
                                action = action,
                                cost = tapCost,
                                tier = tier,
                                orderTarget = orderTarget,
                                orderScore = orderScore or -math.huge,
                            }
                        end
                    end
                end
            end
        end
        table.sort(producers, function(a, b)
            if a.tier ~= b.tier then return a.tier < b.tier end
            if (a.cost <= 0) ~= (b.cost <= 0) then return a.cost <= 0 end
            if a.orderScore ~= b.orderScore then return a.orderScore > b.orderScore end
            return tostring(a.slot) < tostring(b.slot)
        end)
        -- While orders still miss items, generic production keeps two spare
        -- cells for the order producers and never spends the Energy reserve.
        local genericSpare = (smart and hasUncovered) and 3 or 1
        local tapped = false
        for _, candidate in ipairs(producers) do
            if budget <= 0 then break end
            local allowed = true
            if smart and hasUncovered and candidate.tier > 1 then
                allowed = empty > genericSpare
                if allowed and candidate.cost > 0 and energyKnown then
                    allowed = energy - candidate.cost >= State.SMART_ENERGY_RESERVE
                end
            end
            if allowed and sendTap(candidate.action, candidate.slot, candidate.cost) then
                tapped = true
                noteOrderAction(candidate.orderTarget, candidate.action, "slot=" .. tostring(candidate.slot))
                if candidate.tier == 1 then State.setGridStatus("Producing for orders") end
            end
        end
        if tapped then
            State.gridBagTurn = true
            finishCycle()
            return
        end

        local collected = false
        for slot, item in pairs(slots) do
            if budget <= 0 then
                finishCycle()
                return
            end
            if item and not item.Hidden and not item.Locked then
                local def = Data.Items[item.Id]

                if def and def.OnCollect and not State.resourceItemMeta(item.Id, def)
                    and not reservedSlots[slot] then
                    -- Stale/desync guard: collect once; only retry a still-stuck slot
                    -- after ~1.2s, then suppress for >=5s. Never throttles a normal
                    -- collect (the slot's signature changes once it is collected).
                    local csig = tostring(item.Id) .. ":" .. tostring(item.Hidden) .. ":" .. tostring(item.Locked)
                    if staleActionAllow("collect:" .. tostring(slot), csig) then
                        if send("Collect", slot) then collected = true end
                    end
                end
            end
        end
        if collected then
            State.gridBagTurn = true
            finishCycle()
            return
        end
        if processResourcePhase() then
            finishCycle()
            return
        end

        -- Nothing could be sent: explain why on the Auto page.
        if empty == 0 then
            State.setGridStatus("Board full")
        elseif sawNoEnergy and energyKnown and energy <= 0 then
            State.setGridStatus("Waiting for energy")
        elseif sawNoEnergy then
            State.setGridStatus("Waiting for energy")
        elseif smart and hasUncovered and #producers > 0 then
            State.setGridStatus("Keeping space for orders")
        elseif sawCooling then
            State.setGridStatus("Producers cooling down")
        elseif not paidWindowOpen then
            State.setGridStatus("Producing")
        elseif sawProducer then
            State.setGridStatus("Waiting")
        else
            State.setGridStatus("Idle")
        end
    end

    finishCycle()
    State.lastGridCycleDuration = os.clock() - gridCycleStart
    markHeavyWork(State.lastGridCycleDuration)
end

-- ============================ EVENT MERGE GRID =============================
-- One authoritative snapshot per revision feeds every Event action gate; no
-- UI/module/data scan occurs inside the send path.
-- Detailed diagnostics remain private/off; WARN/ERROR entries are bounded.
-- WARN/ERROR lines stay visible either way but keep a tight session cap.
State.eventDiag = function(key, text, level)
    level = level or "DEBUG"
    if not Settings.perfDiag and level ~= "WARN" and level ~= "ERROR" then return end
    State.eventDiagSeen = State.eventDiagSeen or {}
    local cap = 40
    if State.eventDiagSeen[key] == text or (State.eventDiagCount or 0) >= cap then return end
    State.eventDiagSeen[key] = text
    State.eventDiagCount = (State.eventDiagCount or 0) + 1
    UI.log(text, "EventGrid", level)
end

-- Replica updates wake EventMergeGrid once. If an update arrives while the
-- current action is still being dispatched, remember one pending wake and run it
-- after the busy flag is released; no timer is used as confirmation.
State.requestEventGridWake = function(reason, sameRevision)
    if State.closed or not State.running or not Settings.mergeEvent then return false end
    State.eventLastWakeAt = tick()
    local function bumpRevision()
        State.eventWakeEpoch = (State.eventWakeEpoch or 0) + 1
        State.eventRevision = (State.eventRevision or 0) + 1
    end
    if State.eventGridBusy then
        if not sameRevision and not State.eventPendingRevisionDirty then
            bumpRevision()
            State.eventPendingRevisionDirty = true
        end
        State.eventWakePending = true
        return true
    end
    if State.eventWakeQueued then
        -- A real replica mutation arriving behind a queued same-revision retry
        -- still invalidates the cached snapshot exactly once. Further signals in
        -- the same queued batch coalesce onto that revision.
        if not sameRevision and not State.eventQueuedRevisionDirty then
            bumpRevision()
            State.eventQueuedRevisionDirty = true
        end
        return true
    end
    if not sameRevision then bumpRevision() end
    State.eventQueuedRevisionDirty = not sameRevision
    State.eventWakeQueued = true
    local generation = State.eventSchedulerGeneration or 0
    task.defer(function()
        if generation ~= (State.eventSchedulerGeneration or 0) then return end
        State.eventWakeQueued = false
        State.eventQueuedRevisionDirty = false
        if State.closed or not State.running or not Settings.mergeEvent then return end
        if State.eventGridBusy then
            State.eventWakePending = true
            return
        end
        if processEventGrid then State.perfCall("event", processEventGrid) end
    end)
    return true
end

-- One bounded frame waiter services CPU/pressure/limiter deferrals. Repeated
-- requests only tighten its target time; they never create a task.defer chain.
State.scheduleEventGridStep = function(reason, delaySeconds, sameRevision)
    if State.closed or not State.running or not Settings.mergeEvent then return false end
    local target = tick() + math.max(0, tonumber(delaySeconds) or 0)
    local keepRevision = sameRevision ~= false
    State.eventFrameStepReason = reason or State.eventFrameStepReason or "frame-step"
    if State.eventFrameStepQueued then
        State.eventFrameStepAt = math.min(State.eventFrameStepAt or target, target)
        if not keepRevision then State.eventFrameStepSameRevision = false end
        return true
    end
    State.eventFrameStepQueued = true
    State.eventFrameStepAt = target
    State.eventFrameStepSameRevision = keepRevision
    local generation = State.eventSchedulerGeneration or 0
    task.spawn(function()
        while generation == (State.eventSchedulerGeneration or 0)
            and not State.closed and State.running and Settings.mergeEvent do
            Services.RunService.Heartbeat:Wait()
            if tick() >= (State.eventFrameStepAt or 0) then break end
        end
        if generation ~= (State.eventSchedulerGeneration or 0) then return end
        local run = not State.closed and State.running and Settings.mergeEvent
        local wakeReason = State.eventFrameStepReason or "frame-step"
        local wakeSameRevision = State.eventFrameStepSameRevision ~= false
        State.eventFrameStepQueued = false
        State.eventFrameStepAt = nil
        State.eventFrameStepReason = nil
        State.eventFrameStepSameRevision = nil
        if run then State.requestEventGridWake(wakeReason, wakeSameRevision) end
    end)
    return true
end

State.eventNorm = function(value)
    return tostring(value or ""):lower():gsub("[^%w]", "")
end

State.eventIdLooksReal = function(id)
    if type(id) == "number" then return id > 0 end
    if type(id) == "string" then
        local s = id:match("^%s*(.-)%s*$")
        local norm = State.eventNorm(s)
        if s == "" or s == "0" or norm == "none" or norm == "nil" or norm == "empty" then return false end
        for _, marker in ipairs({ "placeholder", "scaffold", "template" }) do
            if norm:find(marker, 1, true) then return false end
        end
        return true
    end
    return false
end

State.eventItemId = function(item)
    if type(item) ~= "table" then return nil end
    return item.Id or item.id or item.ItemId or item.itemId
end

State.eventItemCandidateReal = function(item, destination, mergeSource)
    if type(item) ~= "table" or next(item) == nil then return false end
    -- MergeActions.ValidateMerge rejects only a locked SOURCE. The native
    -- Event grid intentionally permits locked/hidden destination cells so a
    -- merge can reveal the next progression slot.
    if not destination then
        if item.Locked == true then return false end
        if not mergeSource and item.Hidden == true then return false end
    end
    -- Missing case-insensitive markers used to rescan the whole item table five
    -- times. One pass preserves legacy casing support without that hot-path cost.
    for key, value in pairs(item) do
        if value == true then
            local marker = tostring(key):lower()
            if marker == "placeholder" or marker == "isplaceholder" or marker == "template"
                or marker == "scaffold" or marker == "empty" then return false end
        end
    end
    return State.eventIdLooksReal(State.eventItemId(item))
end

State.eventLookupDef = function(lookup, id)
    if type(lookup) ~= "table" or id == nil then return nil end
    return lookup[id] or lookup[tostring(id)] or lookup[tonumber(id)]
end

State.eventGetSlot = function(slots, index)
    if type(slots) ~= "table" or index == nil then return nil end
    local value = slots[index]
    if value == nil then value = slots[tostring(index)] end
    if value == nil then
        local n = tonumber(index)
        if n then value = slots[n] end
    end
    return value
end

State.eventCountOccupiedSlots = function(slots)
    local count = 0
    if type(slots) ~= "table" then return count end
    for _, item in pairs(slots) do
        if type(item) == "table" and next(item) ~= nil
            and State.eventIdLooksReal(State.eventItemId(item)) then count = count + 1 end
    end
    return count
end

State.eventCountFreeSlots = function(slots, capacity)
    capacity = tonumber(capacity)
    if not capacity or capacity <= 0 then return nil end
    return math.max(0, math.floor(capacity) - State.eventCountOccupiedSlots(slots))
end

State.eventSortedSlotKeys = function(slots)
    local out = {}
    if type(slots) ~= "table" then return out end
    for key, item in pairs(slots) do
        if type(item) == "table" and State.eventIdLooksReal(State.eventItemId(item)) then out[#out + 1] = key end
    end
    table.sort(out, function(a, b)
        local na, nb = tonumber(a), tonumber(b)
        if na and nb and na ~= nb then return na < nb end
        return tostring(a) < tostring(b)
    end)
    return out
end

-- Native Dig contract (ReplicatedStorage.ClientModules.ClientGui.Event, tile
-- DragEnd handler, and Shared.EventMergeInfo.<Event>.Items):
--   * the slot item's own definition carries `Diggable = { Health, Dispense }`
--     (DigRock1..6); nothing on the slot or on the grid marks a diggable tile;
--   * the tile is visible (Hidden ~= true) and not Locked;
--   * EventMergeGrid.Tools > 0 - every hit spends one tool;
--   * the board still has one empty cell (MergeActions.FindEmptySlot).
-- Remaining hits live in Slot.Metadata.DigHealth (absent on an untouched rock).
State.eventDigSlotKeys = function(snapshot)
    local keys = {}
    if type(snapshot) ~= "table" or type(snapshot.itemLookup) ~= "table" then return keys end
    for _, slot in ipairs(snapshot.sortedSlotKeys or State.eventSortedSlotKeys(snapshot.slots)) do
        local item = State.eventGetSlot(snapshot.slots, slot)
        local def = type(item) == "table"
            and State.eventLookupDef(snapshot.itemLookup, State.eventItemId(item)) or nil
        if type(def) == "table" and type(def.Diggable) == "table" then keys[#keys + 1] = slot end
    end
    return keys
end

State.eventBoardHasEmptyCell = function(snapshot)
    local grid = type(snapshot) == "table" and snapshot.grid or nil
    local slots = type(grid) == "table" and caseValue(grid, "Slots") or nil
    local capacity = tonumber(snapshot and snapshot.capacity)
    if type(slots) ~= "table" or not capacity or capacity <= 0 then return false end
    for index = 1, math.floor(capacity) do
        if State.eventGetSlot(slots, tostring(index)) == nil then return true end
    end
    return false
end

-- Returns diggable, signature, source, remainingHits. The signature moves with
-- the rock's DigHealth and with the tool counter, so every confirmed hit
-- re-arms the tile for the next one.
State.eventDigEvidence = function(snapshot, slot)
    if type(snapshot) ~= "table" or type(snapshot.grid) ~= "table" then return false, "snapshot-missing" end
    local slots = caseValue(snapshot.grid, "Slots") or snapshot.slots
    local item = State.eventGetSlot(slots, slot)
    if type(item) ~= "table" then return false, "empty" end
    local id = State.eventItemId(item)
    local def = State.eventLookupDef(snapshot.itemLookup, id)
    local spec = type(def) == "table" and def.Diggable or nil
    if type(spec) ~= "table" then return false, "not-diggable" end
    if item.Hidden == true then return false, "hidden" end
    if item.Locked == true then return false, "locked" end
    local maxHealth = math.max(1, math.floor(tonumber(spec.Health) or 1))
    local metadata = type(item.Metadata) == "table" and item.Metadata or nil
    local health = tonumber(metadata and metadata.DigHealth) or maxHealth
    if health <= 0 then return false, "dug-out" end
    local tools = tonumber(caseValue(snapshot.grid, "Tools")) or 0
    if tools <= 0 then return false, "no-tools" end
    if not State.eventBoardHasEmptyCell(snapshot) then return false, "board-full" end
    return true, table.concat({ tostring(id), "hp" .. tostring(health) .. "/" .. tostring(maxHealth),
        "tools" .. tostring(tools) }, ":"), "Diggable", health
end

State.eventIdentity = function(grid, gridKey)
    if type(grid) == "table" then
        for _, key in ipairs({ "EventId", "Id", "Name", "Type" }) do
            local value = caseValue(grid, key)
            if State.eventIdLooksReal(value) then return tostring(value), "grid." .. key end
        end
        for _, key in ipairs({ "Config", "EventConfig", "ConfigName", "ConfigId" }) do
            local value = caseValue(grid, key)
            if typeof(value) == "Instance" then return value.Name, "grid." .. key end
            if type(value) == "table" then
                local id = caseValue(value, "EventId") or caseValue(value, "Id") or caseValue(value, "Name")
                if State.eventIdLooksReal(id) then return tostring(id), "grid." .. key end
            elseif State.eventIdLooksReal(value) then
                return tostring(value), "grid." .. key
            end
        end
    end
    local eventInfo = Data.EventMergeInfo
    if type(eventInfo) == "table" and type(eventInfo.GetActiveEvent) == "function" then
        local ok, active = pcall(eventInfo.GetActiveEvent)
        if ok and type(active) == "table" then
            local activeId = caseValue(active, "Id") or caseValue(active, "EventId")
            if State.eventIdLooksReal(activeId) then
                return tostring(activeId), "EventMergeInfo.GetActiveEvent"
            end
        end
    end
    return tostring(gridKey or "EventMergeGrid"), "grid-key"
end

State.eventGridScore = function(key, grid)
    if type(grid) ~= "table" or type(caseValue(grid, "Slots")) ~= "table" then return nil end
    local name = State.eventNorm(key)
    local leaf = State.eventNorm(tostring(key):match("[^%.]+$") or key)
    -- MergeGrid is the normal board. A generic Slots table is never enough to
    -- authorize the EventMergeGrid remote.
    if leaf == "mergegrid" and name == "mergegrid" then return nil end
    if leaf == "mergegrid" and not name:find("event", 1, true)
        and caseValue(grid, "EventId") == nil and caseValue(grid, "EventConfig") == nil then return nil end
    local eventLinked = name == "eventmergegrid" or leaf == "eventmergegrid"
        or leaf == "eventgrid" or leaf == "mergeevent" or leaf == "eventmerge"
        or name:find("event", 1, true) ~= nil or caseValue(grid, "EventId") ~= nil
        or caseValue(grid, "EventConfig") ~= nil
    if not eventLinked then return nil end
    local score = 0
    if name == "eventmergegrid" then score = score + 200 end
    if name == "eventgrid" or name == "mergeevent" or name == "eventmerge" then score = score + 120 end
    if name:find("event", 1, true) then score = score + 40 end
    if name:find("merge", 1, true) then score = score + 30 end
    if caseValue(grid, "EventId") ~= nil then score = score + 35 end
    if caseValue(grid, "Config") ~= nil or caseValue(grid, "EventConfig") ~= nil then score = score + 25 end
    if caseValue(grid, "Inbox") ~= nil then score = score + 10 end
    return score
end

State.eventFindGrid = function(data)
    if type(data) ~= "table" then return nil end
    local cached = State.eventGridCache
    if cached and cached.root == data and cached.owner and cached.owner[cached.key] == cached.grid
        and State.eventGridScore(cached.path, cached.grid)
        then
        return cached.grid, cached.path, cached.owner, cached.key
    end
    local best, bestScore
    local activeEventId = caseValue(data, "ActiveEventId") or caseValue(data, "CurrentEventId")
    local function consider(owner, key, value, path)
        local score = State.eventGridScore(path, value)
        if score then
            local gridEventId = caseValue(value, "EventId") or caseValue(value, "Id")
            if activeEventId ~= nil and gridEventId ~= nil
                and State.eventNorm(activeEventId) == State.eventNorm(gridEventId) then score = score + 160 end
            if caseValue(value, "Active") == true or caseValue(value, "Unlocked") == true then score = score + 25 end
            if caseValue(value, "Locked") == true or caseValue(value, "Unlocked") == false then score = score - 60 end
        end
        if score and (not bestScore or score > bestScore
            or (score == bestScore and tostring(path) < tostring(best.path))) then
            best = { root = data, grid = value, path = path, owner = owner, key = key }
            bestScore = score
        end
    end
    for key, value in pairs(data) do
        consider(data, key, value, tostring(key))
        local low = State.eventNorm(key)
        if type(value) == "table" and (low:find("event", 1, true) or low:find("reward", 1, true)
            or low:find("feature", 1, true) or low:find("activity", 1, true)
            or low:find("season", 1, true)) then
            local n = 0
            for childKey, child in pairs(value) do
                n = n + 1
                if n > 100 then break end
                consider(value, childKey, child, tostring(key) .. "." .. tostring(childKey))
            end
        end
    end
    State.eventGridCache = best
    if best then
        return best.grid, best.path, best.owner, best.key
    end
    return nil
end

State.eventSlotIdSet = function(slots, sortedSlotKeys)
    local set, list = {}, {}
    for _, key in ipairs(sortedSlotKeys or State.eventSortedSlotKeys(slots)) do
        local id = State.eventItemId(State.eventGetSlot(slots, key))
        local normalized = tostring(id)
        if not set[normalized] then set[normalized], list[#list + 1] = id, normalized end
    end
    table.sort(list)
    return set, list, table.concat(list, ",")
end

State.eventFeatureState = function(grid)
    if type(grid) ~= "table" then return nil, "grid-missing" end
    for _, key in ipairs({ "Locked", "Disabled", "Unavailable" }) do
        if caseValue(grid, key) == true then return false, "grid." .. key .. "=true" end
    end
    for _, key in ipairs({ "Unlocked", "Available", "Active", "Enabled", "CanPlay", "CanMerge" }) do
        if caseValue(grid, key) == false then return false, "grid." .. key .. "=false" end
    end
    for _, key in ipairs({ "Cooldown", "Countdown" }) do
        local value = caseValue(grid, key)
        local remaining = State.timeEvidence and State.timeEvidence(value) or nil
        if value == true or (remaining and remaining > 0) then
            return false, "grid." .. key
        end
    end
    local eventInfo = Data.EventMergeInfo
    if type(eventInfo) == "table" and type(eventInfo.AreEventsUnlocked) == "function" then
        local okUnlocked, unlocked = pcall(eventInfo.AreEventsUnlocked, gameData())
        if okUnlocked and unlocked == false then return false, "EventMergeInfo.AreEventsUnlocked=false" end
        if okUnlocked and unlocked == true then
            local activeId
            if type(eventInfo.GetActiveEvent) == "function" then
                local okActive, active = pcall(eventInfo.GetActiveEvent)
                if okActive and type(active) == "table" then activeId = active.Id or active.EventId end
            end
            local gridId = caseValue(grid, "EventId") or caseValue(grid, "Id")
            if activeId ~= nil and gridId ~= nil
                and State.eventNorm(activeId) ~= State.eventNorm(gridId) then
                return false, "active-event-mismatch"
            end
            return true, "EventMergeInfo.AreEventsUnlocked=true"
        end
    end
    for _, key in ipairs({ "EventUnlocked", "CanPlay", "CanMerge", "Ready", "Available",
        "Active", "Enabled", "Unlocked" }) do
        if caseValue(grid, key) == true then return true, "grid." .. key end
    end
    return nil, "grid-state-unknown"
end

eventItemLookup = function(seed)
    seed = type(seed) == "table" and seed or {}
    local eventId = tostring(seed.eventId or "EventMergeGrid")
    local activeEvent
    if type(Data.EventMergeInfo) == "table"
        and type(Data.EventMergeInfo.GetActiveEvent) == "function" then
        local ok, value = pcall(Data.EventMergeInfo.GetActiveEvent)
        if ok and type(value) == "table" then
            local activeId = caseValue(value, "Id") or caseValue(value, "EventId")
            if activeId == nil or State.eventNorm(activeId) == State.eventNorm(eventId) then
                activeEvent = value
            end
        end
    end
    local gridConfig = seed.grid
        and (caseValue(seed.grid, "Config") or caseValue(seed.grid, "EventConfig"))
    local configRef = gridConfig or activeEvent
    -- Cache identity: event + config reference only. Item defs are static within
    -- an event, so a resolved lookup is final for the session; slot changes never
    -- force a re-require sweep (the old key embedded the slot signature and
    -- re-walked Shared on every new item id). Unresolved (or provisional: found
    -- via BuildItemLookup before any item was on the board) retries every 15s.
    local cacheKey = eventId .. "|" .. tostring(configRef)
    local cached = State.eventLookupCache
    if cached and cached.key == cacheKey then
        local coverageMissing = false
        for _, id in pairs(seed.slotIds or {}) do
            if not State.eventLookupDef(cached.lookup, id) then coverageMissing = true; break end
        end
        local recheck = not cached.meta.resolved
            or (cached.meta.provisional and (seed.slotIdList and #seed.slotIdList or 0) > 0)
            or coverageMissing
        if not recheck or tick() - (cached.at or 0) < 15 then
            return cached.lookup, cached.meta
        end
    end

    local base = {}
    for id, def in pairs(Data.Items or {}) do base[id] = def end
    local candidates, seen = {}, {}
    local function add(source, path, module)
        if source ~= nil and not seen[source] then
            seen[source] = true
            candidates[#candidates + 1] = { source = source, path = path, module = module }
        end
    end
    add(configRef, gridConfig and "grid.Config" or "EventMergeInfo.GetActiveEvent",
        typeof(configRef) == "Instance" and configRef or nil)

    local best
    local function assessCandidate(candidate)
        local config = candidate.source
        if typeof(config) == "Instance" and config:IsA("ModuleScript") then
            local ok, loaded = pcall(require, config)
            config = ok and loaded or nil
        end
        if type(config) == "table" then
            local lookup = caseValue(config, "Items") or caseValue(config, "ItemLookup")
            local viaBuilder = false
            if type(config.BuildItemLookup) == "function" then
                -- EventMergeInfo.BuildItemLookup is a plain function. Passing
                -- the module as an implicit self silently returns the generic
                -- 154-item lookup and omits the active event definitions.
                local ok, built = pcall(config.BuildItemLookup)
                if ok and type(built) == "table" then lookup, viaBuilder = built, true end
            end
            if type(lookup) ~= "table" then
                for _, id in pairs(seed.slotIds or {}) do
                    if State.eventLookupDef(config, id) then lookup = config; break end
                end
            end
            if type(lookup) == "table" then
                local matched = 0
                for _, id in pairs(seed.slotIds or {}) do
                    if State.eventLookupDef(lookup, id) then matched = matched + 1 end
                end
                local score = matched * 100 + (viaBuilder and 50 or 0)
                    + (candidate.source == configRef and 1000 or 0)
                if not best or score > best.score then
                    best = { lookup = lookup, config = config, module = candidate.module,
                        path = candidate.path, matched = matched, score = score,
                        viaBuilder = viaBuilder }
                end
            end
        end
    end

    local total = #(seed.slotIdList or {})
    local assessedConfigRef = candidates[1] and candidates[1].source == configRef
    if assessedConfigRef then
        assessCandidate(candidates[1])
    end

    local wanted = State.eventNorm(eventId)
    local shared = Services.ReplicatedStorage:FindFirstChild("Shared")
    local visited = 0
    if not best or best.matched < total then
        local queue, head = {}, 1
        if shared then
            for _, child in ipairs(shared:GetChildren()) do queue[#queue + 1] = { child, 1 } end
        end
        while head <= #queue and visited < 120 do
            local record = queue[head]
            head = head + 1
            local object, depth = record[1], record[2]
            visited = visited + 1
            local name = State.eventNorm(object.Name)
            local linked = name:find("event", 1, true) or name:find("season", 1, true)
                or name:find("merge", 1, true) or (#wanted >= 4 and name:find(wanted, 1, true))
            if object:IsA("ModuleScript") and linked then add(object, object:GetFullName(), object) end
            if depth < 2 and not object:IsA("ModuleScript") and linked then
                for _, child in ipairs(object:GetChildren()) do queue[#queue + 1] = { child, depth + 1 } end
            end
        end
        -- Name-based scan found nothing: fall back to every root-level Shared
        -- ModuleScript (bounded). Dynamic discovery remains available when the
        -- active config cannot cover the board.
        if #candidates == (configRef ~= nil and 1 or 0) and shared then
            for _, child in ipairs(shared:GetChildren()) do
                if visited >= 180 then break end
                if child:IsA("ModuleScript") then
                    visited = visited + 1
                    add(child, child:GetFullName(), child)
                end
            end
        end
        for index, candidate in ipairs(candidates) do
            if not (assessedConfigRef and index == 1) then assessCandidate(candidate) end
        end
    end
    if Settings.perfDiag then State.perfScan("eventConfig", visited) end

    -- Resolution rule (matches the version where event Tap/Merge worked):
    -- a live slot-id match or the grid's own Config always resolves; a
    -- BuildItemLookup() table also resolves, but only provisionally while the
    -- board is empty (re-checked against real ids once items appear).
    local resolved = best ~= nil and (best.matched > 0 or best.score >= 1000 or best.viaBuilder)
    local provisional = resolved and best.matched == 0 and best.score < 1000
    if resolved then for id, def in pairs(best.lookup) do base[id] = def end end
    local meta = { resolved = resolved, provisional = provisional,
        config = best and best.config or nil, module = best and best.module or nil,
        activeConfig = activeEvent,
        path = best and best.path or "none", matched = best and best.matched or 0,
        total = total, configRef = configRef }
    State.eventLookupCache = { key = cacheKey, lookup = base, meta = meta, at = tick() }
    if Settings.perfDiag then
        State.eventDiag("config:" .. eventId, string.format(
            "[EventConfig] event=%s module=%s matched=%d/%d resolved=%s", eventId,
            meta.path, meta.matched, meta.total, tostring(resolved)), resolved and "DEBUG" or "WARN")
    end
    return base, meta
end

State.eventPayloadSignature = function(value, depth)
    depth = depth or 0
    if depth > 2 then return nil end
    local t = type(value)
    if t == "number" then return value > 0 and tostring(value) or nil end
    if t == "string" then
        local s = value:match("^%s*(.-)%s*$")
        local low = State.eventNorm(s)
        if s == "" or low == "placeholder" or low == "template" or low == "scaffold" or low == "empty" then return nil end
        return s
    end
    if t ~= "table" or next(value) == nil then return nil end
    for _, key in ipairs({ "Placeholder", "IsPlaceholder", "Template", "Scaffold", "Empty" }) do
        if caseValue(value, key) == true then return nil end
    end
    local parts, n = {}, 0
    for key, child in pairs(value) do
        if n >= 16 then break end
        local sig = State.eventPayloadSignature(child, depth + 1)
        if sig then parts[#parts + 1] = tostring(key) .. "=" .. sig; n = n + 1 end
    end
    if #parts == 0 then return nil end
    table.sort(parts)
    return "{" .. table.concat(parts, ",") .. "}"
end


State.eventTransportAvailable = function()
    local replicaId = State.refreshEventCarrier("transport-validation")
    if not replicaId then return false, "event-replica-id-missing" end
    if not Data.ReplicaSignal then return false, "replica-signal-missing" end
    return true, "ReplicaSignal", replicaId
end

-- Dedicated EventMergeGrid carrier. LocalData may prove the session-scoped id,
-- but the verified wire transport is always ReplicaSignal(id,
-- "EventMergeGrid", action, ...); DataReplica is never a send fallback.
-- Returns: attempted, localCallOk, transport, error.
State.fireEventMergeGrid = function(action, slotA, slotB)
    if State.closed or not Settings.mergeEvent then
        return false, false, nil, "toggle-or-closed"
    end

    local transportOk, transport, replicaId = State.eventTransportAvailable()
    if not transportOk then return false, false, nil, transport end

    local payload = { "EventMergeGrid", action }
    if action == "InboxRetrieve" then
        if slotA ~= nil or slotB ~= nil then return false, false, transport, "invalid-inbox-shape" end
    elseif action == "Merge" then
        if slotA == nil or slotB == nil then return false, false, transport, "invalid-merge-shape" end
        payload[#payload + 1] = tostring(slotA)
        payload[#payload + 1] = tostring(slotB)
    elseif action == "Collect" or action == "Dig" or action == "Tap" or action == "TapAutoGen" then
        if slotA == nil or slotB ~= nil then return false, false, transport, "invalid-one-slot-shape" end
        payload[#payload + 1] = tostring(slotA)
    else
        return false, false, transport, "unsupported-action"
    end

    local interval = REMOTE_INTERVALS["EventMergeGrid." .. action] or 0.15
    local limiterKey = table.concat({ "EventMergeGrid", action,
        tostring(slotA or ""), tostring(slotB or ""), tostring(replicaId) }, ":")
    local limiterRemaining = math.max(0, (Limiter.nextAt[limiterKey] or 0) - os.clock())
    if limiterRemaining > 0 then
        return false, false, transport, "limited", limiterRemaining
    end
    if not canFire(limiterKey, interval) then
        return false, false, transport, "limited", interval
    end

    State.perfRemote("EventMergeGrid")
    local ok, err = pcall(function()
        local args = { replicaId }
        for _, value in ipairs(payload) do args[#args + 1] = value end
        Data.ReplicaSignal:FireServer(unpackArgs(args))
    end)
    if ok then return true, true, transport, nil, 0 end
    return true, false, transport, tostring(err), 0
end

State.eventInboxEntryInfo = function(key, entry, lookup)
    local function rejectedStateToken(value)
        local token = State.eventNorm(value)
        if token == "" then return false end
        for _, marker in ipairs({ "locked", "cooldown", "countdown", "wait", "waiting",
            "unavailable", "disabled", "claimed", "used", "placeholder", "scaffold", "template" }) do
            if token == marker or token:sub(1, #marker) == marker
                or token:sub(1, #(marker) + 5) == "state" .. marker
                or token:sub(1, #(marker) + 6) == "status" .. marker then return true end
        end
        return false
    end
    local function knownItemId(value)
        return State.eventIdLooksReal(value)
            and type(State.eventLookupDef(lookup, value)) == "table"
    end
    local function positiveAmount(value)
        if type(value) ~= "table" then return false end
        return (tonumber(caseValue(value, "Amount") or caseValue(value, "Quantity")
            or caseValue(value, "Count")) or 0) > 0
    end
    local t = type(entry)
    if entry == false or entry == nil then return false, nil, false, t end
    if t == "number" or t == "string" then
        if (t == "number" and entry <= 0) or (t == "string" and entry:match("^%s*$")) then
            return false, nil, false, t
        end
        if knownItemId(entry) then return true, "id:" .. tostring(entry), false, t end
        if rejectedStateToken(entry) then return false, nil, false, "state-token" end
        if knownItemId(key) and tonumber(entry) and tonumber(entry) > 0 then
            return true, "dict:" .. tostring(key) .. "x" .. tostring(entry), false, "dictionary"
        end
        return false, nil, true, t .. ":" .. tostring(entry)
    end
    if t ~= "table" or next(entry) == nil then return false, nil, false, t end
    for _, marker in ipairs({ "Placeholder", "IsPlaceholder", "Template", "Scaffold", "Empty" }) do
        if caseValue(entry, marker) == true then return false, nil, false, "placeholder-table" end
    end
    for _, marker in ipairs({ "Locked", "Disabled", "Unavailable", "Claimed", "Used" }) do
        if caseValue(entry, marker) == true then return false, nil, false, "blocked-table" end
    end
    for _, marker in ipairs({ "Available", "Enabled", "CanClaim" }) do
        if caseValue(entry, marker) == false then return false, nil, false, "blocked-table" end
    end
    local id = caseValue(entry, "Id") or caseValue(entry, "ItemId")
    local item = caseValue(entry, "Item")
    if id == nil and type(item) ~= "table" then id = item end
    if knownItemId(id) or (State.eventIdLooksReal(id) and positiveAmount(entry)) then
        return true, "table-id:" .. tostring(id), false, "table-id"
    end
    if rejectedStateToken(id) then return false, nil, false, "state-token" end
    if type(item) == "table" then
        local nestedId = caseValue(item, "Id") or caseValue(item, "ItemId")
        if knownItemId(nestedId) or (State.eventItemCandidateReal(item) and positiveAmount(entry)) then
            return true, "item:" .. tostring(nestedId), false, "table-item"
        end
    end
    local payload = caseValue(entry, "Payload") or caseValue(entry, "Reward")
        or caseValue(entry, "Rewards") or caseValue(entry, "reward")
    local payloadSig = State.eventPayloadSignature(payload)
    if payloadSig and not rejectedStateToken(payloadSig) then
        return true, "payload:" .. payloadSig, false, "table-payload"
    end
    local keys = {}
    for k in pairs(entry) do keys[#keys + 1] = tostring(k) end
    table.sort(keys)
    return false, nil, true, "table{" .. table.concat(keys, ",") .. "}"
end

local function eventInboxRealCount(grid, lookup)
    local inbox = type(grid) == "table" and caseValue(grid, "Inbox") or nil
    if type(inbox) ~= "table" then return 0, "none", 0 end
    local count, ambiguous, parts = 0, 0, {}
    for key, entry in pairs(inbox) do
        local real, sig, unknown, shape = State.eventInboxEntryInfo(key, entry, lookup)
        if real then count = count + 1; parts[#parts + 1] = tostring(key) .. "=" .. tostring(sig) end
        if unknown and Settings.perfDiag then
            ambiguous = ambiguous + 1
            State.eventDiag("inbox-shape:" .. tostring(shape),
                "[EventInbox] ambiguous shape=" .. tostring(shape) .. " key=" .. tostring(key), "WARN")
        elseif unknown then
            ambiguous = ambiguous + 1
        end
    end
    table.sort(parts)
    return count, (#parts > 0 and table.concat(parts, "|") or "none"), ambiguous
end

State.eventInboxAvailable = function(snapshot)
    if type(snapshot) ~= "table" or type(snapshot.grid) ~= "table" then return false, "event-grid-missing" end
    if snapshot.unlockState == false then return false, "explicit-locked:" .. tostring(snapshot.unlockReason) end
    if type(snapshot.inbox) ~= "table" then return false, "inbox-missing" end
    if (snapshot.inboxCount or 0) <= 0 then
        return false, (snapshot.inboxAmbiguous or 0) > 0
            and "placeholder-or-ambiguous" or "empty-or-placeholder"
    end
    if snapshot.freeSlots and snapshot.freeSlots > 0 then
        return true, "real-entries=" .. tostring(snapshot.inboxCount), true
    end
    return false, snapshot.freeSlots == 0 and "grid-full" or "space-unproven", false
end

State.eventCapacityValue = function(value)
    local n = tonumber(value)
    if n and n > 0 then return math.floor(n) end
    if type(value) == "table" then
        local x = tonumber(caseValue(value, "X") or caseValue(value, "Columns"))
        local y = tonumber(caseValue(value, "Y") or caseValue(value, "Rows"))
        if x and y and x > 0 and y > 0 then return math.floor(x * y) end
    elseif typeof(value) == "Vector2" and value.X > 0 and value.Y > 0 then
        return math.floor(value.X * value.Y)
    end
    return nil
end

State.eventCapacity = function(grid, eventNode, config, slots)
    for _, key in ipairs({ "MaxSlots", "Capacity", "Size", "GridSize" }) do
        local n = State.eventCapacityValue(caseValue(grid, key))
        if n then return n, "grid." .. key end
    end
    if type(config) == "table" then
        for _, key in ipairs({ "MaxSlots", "Capacity", "Size", "GridSize" }) do
            local n = State.eventCapacityValue(caseValue(config, key))
            if n then return n, "config." .. key end
        end
    end
    if type(eventNode) == "table" then
        for _, key in ipairs({ "MaxSlots", "Capacity", "Size", "GridSize", "DeclaredSlots" }) do
            local n = State.eventCapacityValue(caseValue(eventNode, key))
            if n then return n, "replica." .. key end
        end
    end
    for _, key in ipairs({ "FreeSlots", "EmptySlots", "AvailableSlots" }) do
        local free = tonumber(caseValue(grid, key))
        if free and free >= 0 then return State.eventCountOccupiedSlots(slots) + math.floor(free), "grid." .. key end
    end
    return nil, "unknown"
end

State.eventCooldownPhase = function(value)
    if value == true then return "cooldown" end
    if value == false then return "ready" end
    if type(value) == "table" then
        value = caseValue(value, "EndsAt") or caseValue(value, "EndAt") or caseValue(value, "Remaining")
            or caseValue(value, "Cooldown") or caseValue(value, "TimeLeft")
    end
    if type(value) == "string" then
        local state = value:lower()
        if state == "ready" or state == "free" or state == "available" or state == "done" then return "ready" end
        if state:find("cooldown", 1, true) or state:find("wait", 1, true) then return "cooldown" end
    end
    if State.timeEvidence then
        local remaining = State.timeEvidence(value)
        if remaining ~= nil then return remaining > 0 and "cooldown" or "ready" end
    end
    local n = tonumber(value)
    if not n then return "unknown" end
    if n <= 0 then return "ready" end
    return "cooldown"
end

State.eventCooldownReady = function(spec, value, storeKnown)
    if value ~= nil then return State.eventCooldownPhase(value) == "ready" end
    -- The observed EventGrid schema keeps only active cooldowns in a sparse
    -- Cooldowns table; a missing slot in that known table means ready.
    if storeKnown then return true end
    if type(spec) ~= "table" then return false end
    local configured = tonumber(spec.Cooldown or spec.CooldownTime or spec.Delay or spec.Interval)
    return configured == nil or configured <= 0
end

State.eventSparseCount = function(value)
    if type(value) ~= "table" then return 0 end
    local count = 0
    for _, entry in pairs(value) do
        if entry ~= nil and entry ~= false and entry ~= 0 and entry ~= ""
            and not (type(entry) == "table" and next(entry) == nil) then count = count + 1 end
    end
    return count
end

State.eventTapCostCompatible = function(spec, grid)
    if type(spec) ~= "table" then return true, "no-cost" end
    local cost = spec.EnergyCost or spec.Cost or spec.Price
    local currency = spec.Currency or spec.CurrencyId or spec.Resource
    if type(cost) == "table" then
        currency = currency or cost.Currency or cost.Type or cost.Id
        cost = cost.Amount or cost.Value or cost.Cost
    end
    cost = tonumber(cost) or 0
    if cost <= 0 then return true, "free" end
    if not currency then return nil, "paid-cost-unscoped" end
    local wallet = caseValue(grid, "Currencies") or caseValue(grid, "Currency")
        or caseValue(grid, "Resources") or caseValue(grid, "Wallet")
    local balance = type(wallet) == "table" and tonumber(caseValue(wallet, tostring(currency))) or nil
    if balance and balance >= cost then return true, "event-balance" end
    if balance then return false, "event-balance-low" end
    return nil, "event-balance-unknown"
end

-- Free-space resolver used by snapshot, preflight and the send path. Proven
-- capacity fields win; with no capacity anywhere, fall back to the pre-c19
-- estimate that shipped when Tap/Inbox worked: holes below the highest numeric
-- occupied slot are certainly free, and an empty grid has at least one free
-- slot. Merge never consults space at all.
State.eventFreeSpace = function(grid, config, slots)
    local capacity = State.eventCapacity(grid, nil, config, slots)
    local free = State.eventCountFreeSlots(slots, capacity)
    if free ~= nil then return free, "capacity" end
    local occupied, maxSlot = 0, 0
    for key, item in pairs(type(slots) == "table" and slots or {}) do
        if type(item) == "table" and next(item) ~= nil
            and State.eventIdLooksReal(State.eventItemId(item)) then
            occupied = occupied + 1
            local n = tonumber(key)
            if n and n > maxSlot then maxSlot = n end
        end
    end
    if occupied == 0 then return 1, "empty-grid-estimate" end
    if maxSlot > 0 then
        local holes = 0
        for i = 1, maxSlot do
            if State.eventGetSlot(slots, i) == nil then holes = holes + 1 end
        end
        return holes, "max-slot-estimate"
    end
    return nil, "unknown"
end

State.eventFirstField = function(sources, keys)
    for _, source in ipairs(sources or {}) do
        if type(source) == "table" then
            for _, key in ipairs(keys or {}) do
                local value = caseValue(source, key)
                if value ~= nil then return value, key end
            end
        end
    end
    return nil
end

State.eventSlotActionSignature = function(snapshot, slot, action)
    snapshot.actionSignatureCache = snapshot.actionSignatureCache or {}
    local cacheKey = tostring(slot) .. "|" .. tostring(action or "")
    local cached = snapshot.actionSignatureCache[cacheKey]
    if cached ~= nil then return cached end
    local item = State.eventGetSlot(snapshot.slots, slot)
    if type(item) ~= "table" then
        snapshot.actionSignatureCache[cacheKey] = "empty"
        return "empty"
    end
    local id = State.eventItemId(item)
    local def = State.eventLookupDef(snapshot.itemLookup, id)
    local cooldownStore = action == "TapAutoGen"
        and (caseValue(snapshot.grid, "AutoGenCooldowns") or caseValue(snapshot.grid, "Cooldowns"))
        or caseValue(snapshot.grid, "Cooldowns")
    local cooldown = State.eventGetSlot(type(cooldownStore) == "table" and cooldownStore or {}, slot)
    local usesStore = caseValue(snapshot.grid, "Uses")
    local uses = State.eventGetSlot(type(usesStore) == "table" and usesStore or {}, slot)
    local queueStore = caseValue(snapshot.grid, "Queues")
    local queue = State.eventGetSlot(type(queueStore) == "table" and queueStore or {}, slot)
    local identity = State.eventFirstField({ item }, { "Uid", "UID", "Guid", "InstanceId" }) or tostring(item)
    local level = State.eventFirstField({ item, def }, { "Level", "Tier", "MergeLevel" })
    local nextId = State.eventFirstField({ item, def }, { "MergesInto", "MergeInto", "NextItem", "Next" })
    local canMerge = State.eventFirstField({ item, def }, { "CanMerge" })
    local function signatureValue(value)
        local payload = State.eventPayloadSignature(value)
        if payload then return payload end
        return type(value) == "table" and "table-empty" or tostring(value)
    end
    local status = {}
    if action == "Tap" or action == "TapAutoGen" then
        local actionField = action == "TapAutoGen" and "AutoGen" or "OnTap"
        status[#status + 1] = actionField .. "=" .. signatureValue(
            State.eventFirstField({ item, def }, { actionField }))
        for _, key in ipairs({ "Ready", "Available", "Enabled", "Active", "CanTap", "CanGenerate" }) do
            status[#status + 1] = key .. "=" .. tostring(State.eventFirstField({ item, def }, { key }))
        end
    end
    local signature = table.concat({ tostring(id), tostring(identity), tostring(level), tostring(nextId),
        tostring(canMerge), tostring(item.Hidden == true), tostring(item.Locked == true),
        State.eventCooldownPhase(cooldown), signatureValue(cooldown), signatureValue(uses),
        signatureValue(queue), table.concat(status, ",") }, ":")
    snapshot.actionSignatureCache[cacheKey] = signature
    return signature
end

State.eventCollectable = function(item, def)
    for _, source in ipairs({ item, def }) do
        if type(source) == "table" then
            for _, key in ipairs({ "OnCollect", "CollectOnly", "Collectable" }) do
                local value = caseValue(source, key)
                if value ~= nil and value ~= false then return true end
            end
        end
    end
    return false
end

State.eventMergeDescriptor = function(snapshot, slot, destination)
    local item = State.eventGetSlot(snapshot.slots, slot)
    if not State.eventItemCandidateReal(item, destination == true, destination ~= true) then
        return nil, "item-invalid"
    end
    -- A Hidden tile is still covered: its id is not shown to the player and the
    -- board only uncovers it next to a merge or a broken rock. Never target it.
    if item.Hidden == true then return nil, "hidden" end
    local id = State.eventItemId(item)
    local def = State.eventLookupDef(snapshot.itemLookup, id)
    if type(def) ~= "table" then
        local directNext = State.eventFirstField({ item }, { "MergesInto", "MergeInto", "NextItem", "Next" })
        local directCanMerge = State.eventFirstField({ item }, { "CanMerge" })
        local directLevel = State.eventFirstField({ item }, { "Level", "Tier", "MergeLevel" })
        -- A real event item may carry its merge tier directly even when the
        -- client config was not resolved.  Equal identity + equal explicit tier
        -- is concrete merge evidence; an id alone remains insufficient.
        if directNext == nil and directCanMerge ~= true and directLevel == nil then
            return nil, "definition-missing"
        end
    end
    for _, source in ipairs({ item, def }) do
        if type(source) == "table" and caseValue(source, "CollectOnly") == true then
            return nil, "collect-only"
        end
    end
    local canMerge = State.eventFirstField({ item, def }, { "CanMerge" })
    if canMerge == false then return nil, "CanMerge=false" end
    local nextId, nextField = State.eventFirstField({ item, def },
        { "MergesInto", "MergeInto", "NextItem", "Next" })
    local level, levelField = State.eventFirstField({ item, def }, { "Level", "Tier", "MergeLevel" })
    if canMerge ~= true and nextId == nil and level == nil then return nil, "merge-proof-missing" end
    local maxLevel = State.eventFirstField({ item, def }, { "MaxLevel" })
    if tonumber(level) and tonumber(maxLevel) and tonumber(level) >= tonumber(maxLevel) then
        return nil, "max-level"
    end
    local identity = State.eventFirstField({ item, def },
        { "MergeIdentity", "MergeId", "MergeGroup", "MergeKey" }) or id
    if not State.eventIdLooksReal(identity) then return nil, "merge-identity-missing" end
    return {
        slot = slot,
        id = id,
        identity = tostring(identity),
        level = level,
        levelField = levelField,
        nextId = nextId,
        nextField = nextField,
        locked = item.Locked == true,
        hidden = item.Hidden == true,
        signature = State.eventSlotActionSignature(snapshot, slot),
    }
end

State.eventMergeCompatible = function(snapshot, slotA, slotB)
    if tostring(slotA) == tostring(slotB) then return false, "same-slot" end
    local a, reasonA = State.eventMergeDescriptor(snapshot, slotA, false)
    if not a then return false, "source-" .. tostring(reasonA) end
    local b, reasonB = State.eventMergeDescriptor(snapshot, slotB, true)
    if not b then return false, "dest-" .. tostring(reasonB) end
    if a.identity ~= b.identity then return false, "identity-mismatch" end
    if (a.level == nil) ~= (b.level == nil) then return false, "level-unproven" end
    if a.level ~= nil and b.level ~= nil and tostring(a.level) ~= tostring(b.level) then
        return false, "level-mismatch"
    end
    if (a.nextId == nil) ~= (b.nextId == nil) then return false, "next-item-unproven" end
    if a.nextId ~= nil and b.nextId ~= nil and tostring(a.nextId) ~= tostring(b.nextId) then
        return false, "next-item-mismatch"
    end
    return true, nil, a, b
end

State.eventActionConsumesSpace = function(spec)
    local explicit = type(spec) == "table" and caseValue(spec, "ConsumesSpace") or nil
    if explicit ~= nil then return explicit == true end
    if type(spec) ~= "table" then return false end
    for _, key in ipairs({ "CreatesItem", "CreatesOutput", "OutputToGrid", "SpawnToGrid" }) do
        if caseValue(spec, key) == true then return true end
    end
    local output = tostring(caseValue(spec, "Output") or caseValue(spec, "Destination") or ""):lower()
    if output == "grid" or output == "slot" then return true end
    return tostring(caseValue(spec, "Type") or ""):lower() == "spawn"
end

State.eventProducerDescriptor = function(snapshot, slot, action)
    local item = State.eventGetSlot(snapshot.slots, slot)
    if not State.eventItemCandidateReal(item) then return nil, "item-invalid" end
    local id = State.eventItemId(item)
    local def = State.eventLookupDef(snapshot.itemLookup, id)
    if type(def) ~= "table" then return nil, "definition-missing" end
    if State.eventCollectable(item, def) then return nil, "collect-only" end
    local field = action == "TapAutoGen" and "AutoGen" or "OnTap"
    local itemSpec = caseValue(item, field)
    if itemSpec == false then return nil, field .. "=false" end
    local rawSpec = itemSpec ~= nil and itemSpec or caseValue(def, field)
    if rawSpec == nil or rawSpec == false then return nil, field .. "-missing" end
    local spec = type(rawSpec) == "table" and rawSpec or {}
    for _, source in ipairs({ item, spec, def }) do
        for _, key in ipairs(action == "TapAutoGen"
            and { "Enabled", "Active", "Available", "Ready", "CanGenerate", "CanTap" }
            or { "Enabled", "Active", "Available", "Ready", "CanTap" }) do
            if type(source) == "table" and caseValue(source, key) == false then
                return nil, key .. "=false"
            end
        end
    end

    local cooldownStore = action == "TapAutoGen"
        and (caseValue(snapshot.grid, "AutoGenCooldowns") or caseValue(snapshot.grid, "Cooldowns"))
        or caseValue(snapshot.grid, "Cooldowns")
    local cooldown = State.eventGetSlot(type(cooldownStore) == "table" and cooldownStore or {}, slot)
    if cooldown == nil then
        cooldown = State.eventFirstField({ item }, { "CooldownRemaining", "Cooldown", "NextAt", "ReadyAt" })
    end
    local ready = State.eventCooldownReady(spec, cooldown, type(cooldownStore) == "table")
    if not ready then
        local positiveReady = cooldown == nil and State.eventFirstField({ item },
            action == "TapAutoGen" and { "Ready", "CanGenerate", "Available" }
                or { "Ready", "CanTap", "Available" }) == true
        if not positiveReady then return nil, cooldown == nil and "cooldown-unknown" or "cooldown-active" end
    end

    local usesStore = caseValue(snapshot.grid, "Uses")
    local uses = State.eventGetSlot(type(usesStore) == "table" and usesStore or {}, slot)
    if uses == nil then uses = State.eventFirstField({ item }, { "UsesLeft", "RemainingUses", "Uses" }) end
    local usesLeft = type(uses) == "table" and tonumber(caseValue(uses, "Remaining")
        or caseValue(uses, "Uses") or caseValue(uses, "Count")) or tonumber(uses)
    if usesLeft ~= nil and usesLeft <= 0 then return nil, "uses-exhausted" end

    local queueStore = caseValue(snapshot.grid, "Queues")
    local queue = State.eventGetSlot(type(queueStore) == "table" and queueStore or {}, slot)
    if caseValue(spec, "QueueRequired") == true and State.eventSparseCount(queue) <= 0 then
        return nil, "queue-required-empty"
    end

    local costOk, costReason = State.eventTapCostCompatible(spec, snapshot.grid)
    if costOk ~= true then return nil, costReason end
    local consumesSpace = State.eventActionConsumesSpace(spec)
    if consumesSpace and (snapshot.freeSlots == nil or snapshot.freeSlots <= 0) then
        return nil, snapshot.freeSlots == nil and "free-space-unknown" or "no-free-slot"
    end
    return {
        action = action,
        slot = slot,
        id = id,
        spec = spec,
        consumesSpace = consumesSpace,
        costReason = costReason,
        signature = State.eventSlotActionSignature(snapshot, slot, action),
    }
end

State.eventCandidateObservedSignature = function(snapshot, candidate)
    if not snapshot or not candidate then return "missing" end
    if candidate.action == "InboxRetrieve" then
        return table.concat({ tostring(snapshot.inboxCount or 0),
            tostring(snapshot.inboxSignature or "none") }, "|")
    end
    if candidate.action == "Merge" then
        return table.concat({ State.eventSlotActionSignature(snapshot, candidate.a),
            State.eventSlotActionSignature(snapshot, candidate.b) }, "|")
    end
    if candidate.action == "Dig" then
        local diggable, evidence = State.eventDigEvidence(snapshot, candidate.a)
        return table.concat({ tostring(diggable), tostring(evidence),
            tostring(State.eventPayloadSignature(State.eventGetSlot(snapshot.slots, candidate.a)) or "empty") }, "|")
    end
    if candidate.action == "Tap" or candidate.action == "TapAutoGen" then
        -- Grid occupancy can change because of a concurrent native merge or
        -- collect.  It is therefore not action-correlated proof for this Tap.
        -- Confirm only the producer slot's own cooldown/uses/queue mutation (or
        -- an action-specific server signal in eventPendingSignalOutcome).
        return State.eventSlotActionSignature(snapshot, candidate.a, candidate.action)
    end
    return State.eventSlotActionSignature(snapshot, candidate.a)
end

State.eventPendingSignalOutcome = function(pending)
    local signal = State.eventLastServerSignal
    if not pending or not signal or (signal.serial or 0) <= (pending.signalSerial or 0) then return nil end
    local action = pending.candidate and pending.candidate.action
    local name = tostring(signal.name or ""):lower()
    local args = signal.args or {}
    local evidence = (name .. " " .. table.concat(args, " ")):lower()
    local function argSeen(value)
        if value == nil or #args == 0 then return true end
        value = tostring(value)
        for _, arg in ipairs(args) do if tostring(arg) == value then return true end end
        return false
    end
    local failedSignal = signal.negative == true or evidence:find("fail", 1, true) ~= nil
        or evidence:find("reject", 1, true) ~= nil
        or evidence:find("denied", 1, true) ~= nil
        or evidence:find("error", 1, true) ~= nil
        or evidence:find("locked", 1, true) ~= nil
        or evidence:find("unavailable", 1, true) ~= nil
        or evidence:find("cooldown", 1, true) ~= nil
        or evidence:find("cancel", 1, true) ~= nil
        or evidence:find("abort", 1, true) ~= nil
    if failedSignal then
        local wireAction = State.eventNorm(args[1])
        local actionToken = State.eventNorm(action)
        local suffix = name:gsub("^eventmergegrid", ""):gsub("^eventmerge", "")
        suffix = suffix:gsub("^eventgrid", ""):gsub("^[^%w]+", "")
        local suffixToken = State.eventNorm(suffix)
        local genericNegative = signal.negative == true
            and (name == "eventmergegrid" or name == "eventgrid")
        local linked = wireAction == actionToken or genericNegative
            or (action == "Merge" and suffixToken:find("merge", 1, true) ~= nil)
            or (action == "InboxRetrieve" and suffixToken:find("inbox", 1, true) ~= nil)
            or (action == "Collect" and suffixToken:find("collect", 1, true) ~= nil)
            or (action == "Dig" and suffixToken:find("dig", 1, true) ~= nil)
            or (action == "TapAutoGen" and (suffixToken:find("autogen", 1, true) ~= nil
                or suffixToken:find("tapautogen", 1, true) ~= nil))
            or (action == "Tap" and suffixToken:find("tap", 1, true) ~= nil
                and suffixToken:find("autogen", 1, true) == nil)
        local slot = action == "Merge" and (pending.candidate.b or pending.candidate.a)
            or pending.candidate.a
        if linked and (wireAction == actionToken or argSeen(slot) or genericNegative) then
            return "rejected", evidence
        end
    end
    local related = false
    if action == "Merge" then
        related = (evidence:find("merged", 1, true) ~= nil
                or evidence:find("merge_complete", 1, true) ~= nil)
            and argSeen(pending.candidate.b or pending.candidate.a)
    elseif action == "InboxRetrieve" then
        related = evidence:find("inbox", 1, true) ~= nil
            and (evidence:find("retriev", 1, true) ~= nil or evidence:find("claim", 1, true) ~= nil
                or evidence:find("receiv", 1, true) ~= nil)
    elseif action == "Collect" then
        related = evidence:find("collect", 1, true) ~= nil and argSeen(pending.candidate.a)
    elseif action == "Dig" then
        related = (evidence:find("dug", 1, true) ~= nil
                or evidence:find("dig_complete", 1, true) ~= nil)
            and argSeen(pending.candidate.a)
    elseif action == "TapAutoGen" then
        related = (evidence:find("autogen", 1, true) ~= nil or evidence:find("auto_gen", 1, true) ~= nil)
            and (evidence:find("spawn", 1, true) ~= nil or evidence:find("generat", 1, true) ~= nil
                or evidence:find("complete", 1, true) ~= nil)
            and argSeen(pending.candidate.a)
    elseif action == "Tap" then
        related = (evidence:find("tapped", 1, true) ~= nil
                or evidence:find("tap_complete", 1, true) ~= nil)
            and argSeen(pending.candidate.a)
    end
    if not related then return nil end
    return "confirmed", evidence
end

State.eventBuildCandidates = function(snapshot)
    local candidates = {
        merge = {}, collect = {}, dig = {}, tap = {}, autogen = {}, inbox = nil,
        reject = { merge = nil, tap = nil, autogen = nil, dig = nil },
        sample = nil,
    }
    if snapshot.unlockState == false or type(snapshot.itemLookup) ~= "table" then return candidates end
    local mergeSources, mergeDestinations = {}, {}
    local eventKey = snapshot.eventKey
    for _, slot in ipairs(snapshot.sortedSlotKeys or State.eventSortedSlotKeys(snapshot.slots)) do
        local item = State.eventGetSlot(snapshot.slots, slot)
        local destinationInfo, descriptorReason = State.eventMergeDescriptor(snapshot, slot, true)
        if destinationInfo then mergeDestinations[#mergeDestinations + 1] = destinationInfo end
        -- Destination validation differs only by the native locked-source rule;
        -- reuse the descriptor for every unlocked source instead of rebuilding it.
        local mergeInfo = item and item.Locked ~= true and destinationInfo or nil
        local mergeReason = item and item.Locked == true and "item-invalid" or descriptorReason
        if mergeInfo then
            mergeSources[#mergeSources + 1] = mergeInfo
        elseif Settings.perfDiag and not candidates.reject.merge then
            candidates.reject.merge = "slot=" .. tostring(slot) .. " " .. tostring(mergeReason)
        end
        if State.eventItemCandidateReal(item) then
            local id = State.eventItemId(item)
            local def = State.eventLookupDef(snapshot.itemLookup, id)
            local proofSig = State.eventSlotActionSignature(snapshot, slot)
            if Settings.perfDiag and not candidates.sample then
                local level = State.eventFirstField({ item, def }, { "Level", "Tier", "MergeLevel" })
                local nextId, nextField = State.eventFirstField({ item, def },
                    { "MergesInto", "MergeInto", "NextItem", "Next" })
                candidates.sample = table.concat({ "slot=" .. tostring(slot), "id=" .. tostring(id),
                    "level=" .. tostring(level), "next=" .. tostring(nextId),
                    "nextField=" .. tostring(nextField), "def=" .. tostring(type(def) == "table") }, " ")
            end
            if type(def) == "table" and State.eventCollectable(item, def) then
                candidates.collect[#candidates.collect + 1] = {
                    action = "Collect", a = slot, id = id, sourceSig = proofSig,
                    consumesSpace = false, freesSpace = true, requiresSpaceRelease = false,
                    dedupeKey = eventKey .. ":Collect:" .. tostring(slot) .. ":" .. tostring(id),
                    stateKey = proofSig,
                }
            end
            local tapInfo, tapReason = State.eventProducerDescriptor(snapshot, slot, "Tap")
            if tapInfo then
                candidates.tap[#candidates.tap + 1] = {
                    action = "Tap", a = slot, id = id, sourceSig = tapInfo.signature,
                    consumesSpace = tapInfo.consumesSpace, requiresSpaceRelease = false,
                    dedupeKey = eventKey .. ":Tap:" .. tostring(slot) .. ":" .. tostring(id),
                    stateKey = tapInfo.signature .. "|grid=" .. tostring(snapshot.slotSignature),
                }
            elseif Settings.perfDiag and not candidates.reject.tap then
                candidates.reject.tap = "slot=" .. tostring(slot) .. " " .. tostring(tapReason)
            end

            local autoInfo, autoReason = State.eventProducerDescriptor(snapshot, slot, "TapAutoGen")
            if autoInfo then
                candidates.autogen[#candidates.autogen + 1] = {
                    action = "TapAutoGen", a = slot, id = id, sourceSig = autoInfo.signature,
                    consumesSpace = autoInfo.consumesSpace, requiresSpaceRelease = false,
                    dedupeKey = eventKey .. ":TapAutoGen:" .. tostring(slot) .. ":" .. tostring(id),
                    stateKey = autoInfo.signature .. "|grid=" .. tostring(snapshot.slotSignature),
                }
            elseif Settings.perfDiag and not candidates.reject.autogen then
                candidates.reject.autogen = "slot=" .. tostring(slot) .. " " .. tostring(autoReason)
            end
        end
    end

    local function descriptorsCompatible(a, b)
        if a.identity ~= b.identity then return false, "identity-mismatch" end
        if (a.level == nil) ~= (b.level == nil) then return false, "level-unproven" end
        if a.level ~= nil and tostring(a.level) ~= tostring(b.level) then
            return false, "level-mismatch"
        end
        if (a.nextId == nil) ~= (b.nextId == nil) then return false, "next-item-unproven" end
        if a.nextId ~= nil and tostring(a.nextId) ~= tostring(b.nextId) then
            return false, "next-item-mismatch"
        end
        return true
    end
    local function descriptorBucketKey(descriptor)
        return table.concat({ tostring(descriptor.identity),
            descriptor.level == nil and "level:nil" or ("level:" .. tostring(descriptor.level)),
            descriptor.nextId == nil and "next:nil" or ("next:" .. tostring(descriptor.nextId)) }, "\31")
    end
    local destinationBuckets = {}
    for _, destination in ipairs(mergeDestinations) do
        local bucketKey = descriptorBucketKey(destination)
        local bucket = destinationBuckets[bucketKey]
        if not bucket then bucket = {}; destinationBuckets[bucketKey] = bucket end
        bucket[#bucket + 1] = destination
    end
    -- A locked twin is the better target: the merge unlocks that tile and the
    -- second free copy stays usable (free+free would leave the lock in place).
    for _, bucket in pairs(destinationBuckets) do
        table.sort(bucket, function(x, y)
            if x.locked ~= y.locked then return x.locked end
            local nx, ny = tonumber(x.slot), tonumber(y.slot)
            if nx and ny and nx ~= ny then return nx < ny end
            return tostring(x.slot) < tostring(y.slot)
        end)
    end
    local usedSlots = {}
    for _, source in ipairs(mergeSources) do
        local sourceKey = tostring(source.slot)
        local bucket = destinationBuckets[descriptorBucketKey(source)] or {}
        if not usedSlots[sourceKey] then for _, destination in ipairs(bucket) do
            local destinationKey = tostring(destination.slot)
            if sourceKey ~= destinationKey and not usedSlots[destinationKey] then
                local compatible, reason = descriptorsCompatible(source, destination)
                if compatible then
                    usedSlots[sourceKey], usedSlots[destinationKey] = true, true
                    local candidate = {
                        action = "Merge", a = source.slot, b = destination.slot, id = source.id,
                        sourceSig = source.signature, destSig = destination.signature,
                        consumesSpace = false, freesSpace = true, requiresSpaceRelease = false,
                        dedupeKey = eventKey .. ":Merge:" .. sourceKey .. ":" .. destinationKey
                            .. ":" .. tostring(source.identity) .. ":" .. tostring(source.level),
                        stateKey = source.signature .. "|" .. destination.signature,
                    }
                    candidates.merge[#candidates.merge + 1] = candidate
                    break
                elseif Settings.perfDiag and not candidates.reject.merge then
                    candidates.reject.merge = "slots=" .. tostring(source.slot) .. ","
                        .. tostring(destination.slot) .. " " .. tostring(reason)
                end
            end
        end
        end
    end
    if Settings.perfDiag and #mergeSources > 0 and #candidates.merge == 0 and not candidates.reject.merge then
        candidates.reject.merge = "no-compatible-pair"
    end

    for _, slot in ipairs(snapshot.digSlotKeys or State.eventDigSlotKeys(snapshot)) do
        local diggable, digSig, digSource, hits = State.eventDigEvidence(snapshot, slot)
        if diggable then
            candidates.dig[#candidates.dig + 1] = {
                action = "Dig", a = tostring(slot), sourceSig = digSig, digSource = digSource,
                hits = hits, consumesSpace = true, requiresSpaceRelease = false,
                dedupeKey = eventKey .. ":Dig:" .. tostring(slot),
                stateKey = digSig,
            }
        elseif Settings.perfDiag and not candidates.reject.dig then
            candidates.reject.dig = "slot=" .. tostring(slot) .. " " .. tostring(digSig)
        end
    end
    -- Fewest remaining hits first: that rock breaks soonest, frees its cell and
    -- uncovers the hidden tiles next to it. Ties keep the board order.
    table.sort(candidates.dig, function(x, y)
        if x.hits ~= y.hits then return x.hits < y.hits end
        local nx, ny = tonumber(x.a), tonumber(y.a)
        if nx and ny and nx ~= ny then return nx < ny end
        return tostring(x.a) < tostring(y.a)
    end)
    return candidates
end


State.buildEventSnapshot = function(data)
    data = data or gameData()
    local snapshot = { data = data, unlockState = nil, unlockReason = "data-missing" }
    if type(data) ~= "table" then return snapshot end
    local grid, gridKey, gridOwner, gridOwnerKey = State.eventFindGrid(data)
    snapshot.grid, snapshot.gridKey = grid, gridKey
    snapshot.gridOwner, snapshot.gridOwnerKey = gridOwner, gridOwnerKey
    if type(grid) ~= "table" then snapshot.unlockReason = "grid-missing"; return snapshot end

    snapshot.slots = caseValue(grid, "Slots") or {}
    snapshot.inbox = caseValue(grid, "Inbox") or {}
    snapshot.actionSeq = tonumber(caseValue(grid, "ActionSeq"))
    snapshot.serverSeq = tonumber(caseValue(grid, "ServerSeq"))
    snapshot.sortedSlotKeys = State.eventSortedSlotKeys(snapshot.slots)
    snapshot.unlockState, snapshot.unlockReason = State.eventFeatureState(grid)
    snapshot.eventId, snapshot.eventIdReason = State.eventIdentity(grid, gridKey)
    snapshot.slotIds, snapshot.slotIdList, snapshot.slotIdSignature =
        State.eventSlotIdSet(snapshot.slots, snapshot.sortedSlotKeys)
    snapshot.itemLookup, snapshot.lookupMeta = eventItemLookup(snapshot)
    snapshot.digSlotKeys = State.eventDigSlotKeys(snapshot)
    snapshot.inboxCount, snapshot.inboxSignature, snapshot.inboxAmbiguous =
        eventInboxRealCount(grid, snapshot.itemLookup)
    local capacityConfig = snapshot.lookupMeta
        and (snapshot.lookupMeta.activeConfig or snapshot.lookupMeta.config)
    snapshot.capacity, snapshot.capacityReason = State.eventCapacity(grid, nil,
        capacityConfig, snapshot.slots)
    snapshot.occupiedSlots = #snapshot.sortedSlotKeys
    if snapshot.capacity ~= nil then
        snapshot.freeSlots = math.max(0, snapshot.capacity - snapshot.occupiedSlots)
        snapshot.freeSpaceReason = snapshot.capacityReason
    else
        snapshot.freeSlots, snapshot.freeSpaceReason = State.eventFreeSpace(grid,
            capacityConfig, snapshot.slots)
    end

    local generations = {}
    for _, key in ipairs({ "Generation", "EventGeneration", "GridGeneration", "RoundId" }) do
        local value = caseValue(grid, key)
        if value ~= nil then generations[#generations + 1] = key .. "=" .. tostring(value) end
    end
    snapshot.generationSignature = #generations > 0 and table.concat(generations, ",") or "none"
    snapshot.eventKey = table.concat({ tostring(snapshot.eventId), tostring(snapshot.gridKey),
        tostring(snapshot.grid), tostring(snapshot.lookupMeta and snapshot.lookupMeta.configRef) }, "|")

    local slotParts = {}
    for _, slot in ipairs(snapshot.sortedSlotKeys) do
        slotParts[#slotParts + 1] = tostring(slot) .. "=" .. State.eventSlotActionSignature(snapshot, slot)
    end
    snapshot.slotSignature = #slotParts > 0 and table.concat(slotParts, "|") or "empty"
    snapshot.signature = table.concat({ snapshot.eventKey, snapshot.slotSignature,
        tostring(snapshot.inboxSignature), tostring(snapshot.capacity), tostring(snapshot.unlockState),
        tostring(snapshot.generationSignature) }, "#")
    snapshot.diagSignature = snapshot.signature:sub(1, 120)
    snapshot.transportAvailable, snapshot.transportReason = State.eventTransportAvailable()
    snapshot.candidates = State.eventBuildCandidates(snapshot)

    snapshot.inboxAvailable, snapshot.inboxReason, snapshot.inboxReadyNow =
        State.eventInboxAvailable(snapshot)
    if snapshot.inboxAvailable then
        snapshot.candidates.inbox = {
            action = "InboxRetrieve",
            inboxSig = snapshot.inboxSignature,
            consumesSpace = true,
            requiresSpaceRelease = false,
            dedupeKey = snapshot.eventKey .. ":InboxRetrieve",
            stateKey = snapshot.inboxSignature .. ":slots=" .. snapshot.slotSignature,
        }
    end

    if Settings.perfDiag then
        local c = snapshot.candidates
        local eventReplicaId = tonumber(Data.ReplicaIDs and Data.ReplicaIDs.EventMergeGrid)
        local diagFingerprint = table.concat({ tostring(snapshot.unlockState), tostring(snapshot.unlockReason),
        tostring(snapshot.transportAvailable), tostring(#c.collect), tostring(#c.merge),
        tostring(c.inbox ~= nil), tostring(#c.dig), tostring(#c.tap), tostring(#c.autogen),
        tostring(snapshot.freeSlots), tostring(snapshot.diagSignature) }, "|")
        if State.eventLastDiagFingerprint ~= diagFingerprint then
            State.eventLastDiagFingerprint = diagFingerprint
            State.eventDiag("state", string.format(
            "[EventGrid] state=%s reason=%s path=%s replica=%s free=%s sig=%s",
            snapshot.unlockState == true and "positive"
                or (snapshot.unlockState == false and "negative" or "unknown"),
            tostring(snapshot.unlockReason), tostring(snapshot.gridKey),
            tostring(eventReplicaId or snapshot.transportReason), tostring(snapshot.freeSlots),
            tostring(snapshot.diagSignature)), "DEBUG")
            State.eventDiag("candidates", string.format(
            "[EventGrid] candidates collect=%d merge=%d inbox=%d dig=%d tap=%d autogen=%d",
            #c.collect, #c.merge, c.inbox and snapshot.inboxCount or 0, #c.dig, #c.tap, #c.autogen), "DEBUG")
            if c.sample then State.eventDiag("sample", "[EventGrid] sample " .. c.sample, "DEBUG") end
            if #c.merge == 0 and c.reject.merge then
                State.eventDiag("merge-reject", "[EventGrid] Merge rejected: " .. c.reject.merge, "DEBUG")
            end
            if #c.tap == 0 and c.reject.tap then
                State.eventDiag("tap-reject", "[EventGrid] Tap rejected: " .. c.reject.tap, "DEBUG")
            end
            if #c.autogen == 0 and c.reject.autogen then
                State.eventDiag("autogen-reject", "[EventGrid] TapAutoGen rejected: " .. c.reject.autogen, "DEBUG")
            end
            if not c.inbox then
                State.eventDiag("inbox-block", "[EventGrid] blocked inbox reason=" .. tostring(snapshot.inboxReason), "DEBUG")
            end
        end
    end
    return snapshot
end


State.eventPreflight = function(snapshot, candidate)
    if State.closed or not Settings.mergeEvent or automationPausedForUi() then
        return false, "toggle-or-closed"
    end
    if type(snapshot) ~= "table" or type(candidate) ~= "table" or type(snapshot.grid) ~= "table" then
        return false, "snapshot-missing"
    end
    local featureState, featureReason = State.eventFeatureState(snapshot.grid)
    if featureState ~= true then return false, featureReason end
    if not snapshot.gridOwner or snapshot.gridOwner[snapshot.gridOwnerKey] ~= snapshot.grid then
        return false, "grid-replaced"
    end
    local currentSlots = caseValue(snapshot.grid, "Slots")
    if type(currentSlots) ~= "table" or currentSlots ~= snapshot.slots then
        return false, "slots-replaced"
    end
    -- Slots mutate in place. Candidate construction caches signatures for one
    -- revision, but every send preflight must compare against live fields.
    snapshot.actionSignatureCache = {}
    local transportOk, transportReason = State.eventTransportAvailable()
    if not transportOk then return false, transportReason end

    if candidate.action == "InboxRetrieve" then
        local count, sig = eventInboxRealCount(snapshot.grid, snapshot.itemLookup)
        if count <= 0 or sig ~= candidate.inboxSig then return false, "inbox-changed" end
        local free = State.eventFreeSpace(snapshot.grid,
            snapshot.lookupMeta
                and (snapshot.lookupMeta.activeConfig or snapshot.lookupMeta.config), currentSlots)
        if free == nil or free <= 0 then return false, "inbox-space-unavailable" end
        return true
    end

    if candidate.action == "Dig" then
        -- Live re-read: tile still a visible rock, a tool left, a free cell.
        local diggable, digSig = State.eventDigEvidence(snapshot, candidate.a)
        if not diggable or digSig ~= candidate.sourceSig then return false, "dig-state-changed" end
        return true
    end

    if candidate.action == "Merge" then
        if State.eventSlotActionSignature(snapshot, candidate.a) ~= candidate.sourceSig
            or State.eventSlotActionSignature(snapshot, candidate.b) ~= candidate.destSig then
            return false, "merge-state-changed"
        end
        local compatible, reason = State.eventMergeCompatible(snapshot, candidate.a, candidate.b)
        if not compatible then return false, reason end
        return true
    end

    local source = State.eventGetSlot(currentSlots, candidate.a)
    if not State.eventItemCandidateReal(source)
        or tostring(State.eventItemId(source)) ~= tostring(candidate.id) then
        return false, "source-invalid"
    end
    if candidate.action == "Collect" then
        if State.eventSlotActionSignature(snapshot, candidate.a) ~= candidate.sourceSig then
            return false, "source-changed"
        end
        local def = State.eventLookupDef(snapshot.itemLookup, candidate.id)
        if type(def) ~= "table" or not State.eventCollectable(source, def) then
            return false, "collect-proof-missing"
        end
        return true
    end
    if candidate.action == "Tap" or candidate.action == "TapAutoGen" then
        snapshot.freeSlots = State.eventFreeSpace(snapshot.grid,
            snapshot.lookupMeta
                and (snapshot.lookupMeta.activeConfig or snapshot.lookupMeta.config), currentSlots)
        local producer, reason = State.eventProducerDescriptor(snapshot, candidate.a, candidate.action)
        if not producer then return false, reason end
        if producer.signature ~= candidate.sourceSig then return false, "producer-state-changed" end
        return true
    end
    return false, "action-unknown"
end


processEventGrid = function()
    if State.closed or not Settings.mergeEvent or State.eventGridBusy then
        return false
    end
    if automationPausedForUi() then
        State.eventPendingDeadlineExpired = true
        return false
    end
    local generation = State.eventSchedulerGeneration or 0
    State.eventPendingDeadlineExpired = nil
    State.eventGridBusy = true
    State.eventGridBusyGeneration = generation
    local worked = false
    local ok, err = xpcall(function()
        local revision = State.eventRevision or 0
        local snapshotCache = State.eventSnapshotCache
        local snapshot = snapshotCache and snapshotCache.revision == revision
            and snapshotCache.snapshot or nil
        if not snapshot then
            local gridWorkToken = gridFrameAcquire("event")
            if not gridWorkToken then
                State.scheduleEventGridStep("cpu-budget", 0)
                return
            end
            local snapshotStarted = Settings.perfDiag and os.clock() or nil
            snapshot = State.buildEventSnapshot(gameData())
            gridFrameRelease(gridWorkToken)
            if snapshotStarted then
                State.perfRecord("eventSnapshot", os.clock() - snapshotStarted)
            end
            -- Keep one coherent snapshot, then move dispatch to the next frame.
            -- Any revision observed during the yield discards this snapshot.
            State.perfYield(0)
            if generation ~= (State.eventSchedulerGeneration or 0)
                or State.closed or not Settings.mergeEvent then return end
            if automationPausedForUi() then
                State.eventPendingDeadlineExpired = true
                return
            end
            if (State.eventRevision or 0) ~= revision then
                State.eventWakePending = true
                return
            end
            snapshot.revision = revision
            State.eventSnapshotCache = { revision = revision, snapshot = snapshot }
        end
        if not snapshot.grid then
            return
        end
        local featureWas = State.eventLastFeatureState
        State.eventLastFeatureState = snapshot.unlockState
        if snapshot.unlockState ~= true then
            State.eventActionState = nil
            return
        end
        if not snapshot.transportAvailable then
            State.eventDiag("transport-wait", "[EventGrid] waiting for verified EventMergeGrid carrier: "
                .. tostring(snapshot.transportReason), "WARN")
            return
        end

        local actionState = State.eventActionState
        if not actionState or actionState.eventKey ~= snapshot.eventKey or featureWas == false then
            actionState = { eventKey = snapshot.eventKey, epoch = snapshot.generationSignature,
                fired = {}, failed = {}, pending = {}, attempts = {}, order = {} }
            State.eventActionState = actionState
        end
        actionState.fired = actionState.fired or {}
        actionState.failed = actionState.failed or {}
        actionState.pending = actionState.pending or {}
        actionState.attempts = actionState.attempts or {}
        actionState.order = actionState.order or {}
        if actionState.epoch ~= snapshot.generationSignature then
            actionState.epoch = snapshot.generationSignature
            actionState.fired = {}
            actionState.failed = {}
            actionState.pending = {}
            actionState.attempts = {}
            actionState.order = {}
            actionState.pendingDeadlineAt = nil
            actionState.inboxNextAt = nil
        end

        local function confirmPending(current, key, pending)
            if not pending or current.eventKey ~= actionState.eventKey then return "pending" end
            local after = State.eventCandidateObservedSignature(current, pending.candidate)
            local action = pending.candidate and pending.candidate.action
            local observedChanged = after ~= pending.beforeSig
            local confirmedCount = 1
            if action == "InboxRetrieve" then
                local beforeInbox = tonumber(pending.beforeInboxCount)
                local afterInbox = tonumber(current.inboxCount)
                local removed = beforeInbox and afterInbox and math.max(0, beforeInbox - afterInbox) or 0
                local beforeOccupied = tonumber(pending.beforeOccupiedSlots)
                local afterOccupied = tonumber(current.occupiedSlots)
                local beforeFree = tonumber(pending.beforeFreeSlots)
                local afterFree = tonumber(current.freeSlots)
                local occupiedIncreased = beforeOccupied ~= nil and afterOccupied ~= nil
                    and afterOccupied > beforeOccupied
                local freeDecreased = beforeFree ~= nil and afterFree ~= nil and afterFree < beforeFree
                local actionAdvanced = pending.beforeActionSeq ~= nil and current.actionSeq ~= nil
                    and current.actionSeq ~= pending.beforeActionSeq
                local serverAdvanced = pending.beforeServerSeq ~= nil and current.serverSeq ~= nil
                    and current.serverSeq ~= pending.beforeServerSeq
                -- A simultaneous Inbox insert can keep its count unchanged.
                -- Accept the directional slot fill only when a native sequence
                -- advanced; a merge/collect cannot mimic that direction.
                observedChanged = removed > 0
                    or ((occupiedIncreased or freeDecreased) and (actionAdvanced or serverAdvanced))
                confirmedCount = math.min(tonumber(pending.count) or 1, removed)
            elseif action == "Tap" or action == "TapAutoGen" then
                local beforeFree = tonumber(pending.beforeFreeSlots)
                local afterFree = tonumber(current.freeSlots)
                local beforeOccupied = tonumber(pending.beforeOccupiedSlots)
                local afterOccupied = tonumber(current.occupiedSlots)
                local occupancyConsumed = pending.candidate.consumesSpace == true
                    and beforeFree ~= nil and afterFree ~= nil and afterFree < beforeFree
                    and beforeOccupied ~= nil and afterOccupied ~= nil
                    and afterOccupied > beforeOccupied
                -- A producer mutation is strongest.  For spawn-style taps, a
                -- directional free-slot decrease + occupied-slot increase is
                -- also coherent; a native merge freeing space cannot confirm it.
                observedChanged = observedChanged or occupancyConsumed
            end
            local signalOutcome, signalDetail = State.eventPendingSignalOutcome(pending)
            if signalOutcome == "rejected" then
                actionState.pending[key] = nil
                actionState.fired[key] = nil
                actionState.attempts[key] = nil
                actionState.failed[key] = {
                    sig = pending.stateKey,
                    wakeEpoch = State.eventWakeEpoch or 0,
                    sticky = true,
                }
                State.eventDiag("rejected:" .. tostring(pending.candidate.action),
                    "[EventGrid] " .. tostring(pending.candidate.action)
                        .. " rejected by server signal=" .. tostring(signalDetail), "WARN")
                return "rejected"
            end
            -- Inbox transfer success must be proven by the replicated inbox/grid
            -- mutation.  A positive server signal is only an early wake for that
            -- action; it cannot release the pending tombstone by itself.
            local signalConfirmed = signalOutcome == "confirmed" and action ~= "InboxRetrieve"
            if not observedChanged and not signalConfirmed then
                if tick() < (tonumber(pending.deadline) or 0) then return "pending" end
                actionState.pending[key] = nil
                actionState.fired[key] = nil
                if (tonumber(pending.attempts) or 1) < 2 then
                    actionState.attempts[key] = {
                        sig = pending.stateKey,
                        count = tonumber(pending.attempts) or 1,
                    }
                    State.eventDiag("retry:" .. tostring(action),
                        "[EventGrid] " .. tostring(action)
                            .. " unconfirmed; one controlled retry", "WARN")
                    return "retry"
                end
                actionState.attempts[key] = nil
                actionState.failed[key] = { sig = pending.stateKey, sticky = true }
                State.eventDiag("timeout:" .. tostring(action),
                    "[EventGrid] " .. tostring(action)
                        .. " had no server/replica confirmation; unchanged candidate suppressed", "WARN")
                return "expired"
            end
            if confirmedCount <= 0 then confirmedCount = 1 end
            actionState.pending[key] = nil
            actionState.attempts[key] = nil
            if action == "Merge" then
                State.sessionMerges = State.sessionMerges + 1
                UI.bumpActionCounter("evmerge", 1)
            elseif action == "Collect" then
                UI.bumpActionCounter("evcollect", 1)
            elseif action == "InboxRetrieve" then
                UI.bumpActionCounter("evinbox", confirmedCount)
                actionState.inboxNextAt = tick() + State.sharedMergeInterval(
                    State.effectiveEventInboxSpeed())
            elseif action == "Dig" then
                UI.bumpActionCounter("evdig", 1)
            elseif action == "TapAutoGen" then
                UI.bumpActionCounter("evautogen", 1)
            elseif action == "Tap" then
                UI.bumpActionCounter("evtap", 1)
            end
            if Settings.perfDiag then
                State.eventDiag("confirmed:" .. tostring(action),
                    "[EventGrid] " .. tostring(action) .. " confirmed proof="
                        .. tostring(signalConfirmed and signalDetail or "state-change"), "DEBUG")
            end
            return "confirmed"
        end

        local pendingUnchanged, earliestPendingDeadline = false, nil
        for _, key in ipairs(State.keySnapshot(actionState.pending)) do
            local pending = actionState.pending[key]
            if pending and confirmPending(snapshot, key, pending) == "pending" then
                pendingUnchanged = true
                local deadline = tonumber(pending.deadline) or tick()
                earliestPendingDeadline = math.min(earliestPendingDeadline or deadline, deadline)
            end
        end
        if pendingUnchanged then
            if actionState.pendingDeadlineAt ~= earliestPendingDeadline then
                actionState.pendingDeadlineAt = earliestPendingDeadline
                local pendingState, deadline = actionState, earliestPendingDeadline
                task.delay(math.max(0.05, deadline - tick()), function()
                    if not State.closed and State.running and Settings.mergeEvent
                        and generation == (State.eventSchedulerGeneration or 0)
                        and State.eventActionState == pendingState
                        and pendingState.pendingDeadlineAt == deadline then
                        pendingState.pendingDeadlineAt = nil
                        if automationPausedForUi() then
                            State.eventPendingDeadlineExpired = true
                        else
                            State.requestEventGridWake("pending-deadline")
                        end
                    end
                end)
            end
            return
        end
        actionState.pendingDeadlineAt = nil

        local present = {}
        local function markPresent(candidate)
            if candidate then present[candidate.dedupeKey] = true end
        end
        for _, name in ipairs({ "collect", "merge", "dig", "tap", "autogen" }) do
            for _, candidate in ipairs(snapshot.candidates[name]) do markPresent(candidate) end
        end
        markPresent(snapshot.candidates.inbox)
        for _, key in ipairs(State.keySnapshot(actionState.fired)) do
            if not present[key] and not actionState.pending[key] then
                actionState.fired[key] = nil
            end
        end
        for _, key in ipairs(State.keySnapshot(actionState.failed)) do
            if not present[key] then actionState.failed[key] = nil end
        end
        for _, key in ipairs(State.keySnapshot(actionState.attempts)) do
            if not present[key] then actionState.attempts[key] = nil end
        end
        if actionState.transportFailedWakeEpoch == (State.eventWakeEpoch or 0) then
            return
        elseif actionState.transportFailedWakeEpoch ~= nil then
            actionState.transportFailedWakeEpoch = nil
        end

        local ordered = {}
        local function append(list)
            for _, candidate in ipairs(list or {}) do ordered[#ordered + 1] = candidate end
        end
        -- Full board: merge first to create room. With proven room: drain the
        -- real inbox first. Every successful mutation is confirmed and the next
        -- pass rebuilds a fresh snapshot before choosing again.
        if snapshot.freeSlots == 0 then
            append(snapshot.candidates.merge)
            append(snapshot.candidates.collect)
        else
            if snapshot.candidates.inbox then
                local inboxDelay = math.max(0, (actionState.inboxNextAt or 0) - tick())
                if inboxDelay <= 0 then
                    ordered[#ordered + 1] = snapshot.candidates.inbox
                else
                    -- Pace only InboxRetrieve. Merge/Collect/Tap candidates remain
                    -- eligible in this pass while the confirmed inbox delay runs.
                    State.scheduleEventGridStep("inbox-speed", inboxDelay)
                end
            end
            append(snapshot.candidates.merge)
            append(snapshot.candidates.collect)
        end
        append(snapshot.candidates.dig)
        append(snapshot.candidates.tap)
        append(snapshot.candidates.autogen)

        local function candidateReady(candidate)
            if candidate.action == "InboxRetrieve"
                and tick() < (actionState.inboxNextAt or 0) then
                State.scheduleEventGridStep("inbox-speed",
                    math.max(0.01, actionState.inboxNextAt - tick()))
                return false
            end
            local record = actionState.fired[candidate.dedupeKey]
            local failed = actionState.failed[candidate.dedupeKey]
            local failedSameState = failed and failed.sig == candidate.stateKey
                and (failed.sticky or failed.wakeEpoch == (State.eventWakeEpoch or 0))
            if not (record and record.sig == candidate.stateKey) and not failedSameState then
                local valid, reason = State.eventPreflight(snapshot, candidate)
                if valid then return true end
                if Settings.perfDiag then
                    State.eventDiag("preflight:" .. tostring(candidate.action),
                        "[EventGrid] blocked " .. tostring(candidate.action)
                            .. " reason=" .. tostring(reason), "DEBUG")
                end
            end
            return false
        end
        local chosen = nil
        for _, candidate in ipairs(ordered) do
            if candidateReady(candidate) then chosen = candidate; break end
        end
        if not chosen then
            return
        end
        if chosen.action == "Merge" then
            if Settings.processGrid and State.sharedMergeTurn == "main" then
                State.eventMergeYieldToMain = true
                State.scheduleEventGridStep("shared-merge-fairness",
                    State.sharedMergeInterval(Settings.mergeSpeed))
                return
            end
            local mergeCadence = State.sharedMergeInterval(Settings.mergeSpeed)
            local remaining = math.max(0, (State.eventNextMergeAt or 0) - tick())
            if remaining > 0 then
                State.scheduleEventGridStep("merge-speed", remaining)
                return
            end
        end
        local pressureOk, pressureWait = gridPressureCanSend("event", 3, 0.30, false)
        if not pressureOk then
            State.scheduleEventGridStep("pressure", pressureWait)
            return
        end
        if not gridRemoteFrameAvailable("event") then
            State.scheduleEventGridStep("remote-frame", 0)
            return
        end

        local function rememberDispatch(candidate, beforeSig, count)
            local attemptRecord = actionState.attempts[candidate.dedupeKey]
            local attempts = attemptRecord and attemptRecord.sig == candidate.stateKey
                and (tonumber(attemptRecord.count) or 0) + 1 or 1
            actionState.attempts[candidate.dedupeKey] = {
                sig = candidate.stateKey,
                count = attempts,
            }
            local firedRecord = { sig = candidate.stateKey }
            actionState.transportFailedWakeEpoch = nil
            actionState.failed[candidate.dedupeKey] = nil
            actionState.fired[candidate.dedupeKey] = firedRecord
            actionState.order[#actionState.order + 1] = {
                key = candidate.dedupeKey,
                record = firedRecord,
            }
            if #actionState.order > 256 then
                local oldest = table.remove(actionState.order, 1)
                local oldestKey = type(oldest) == "table" and oldest.key or oldest
                local oldestRecord = type(oldest) == "table" and oldest.record or nil
                if oldestKey and (oldestRecord == nil or actionState.fired[oldestKey] == oldestRecord) then
                    actionState.fired[oldestKey] = nil
                    actionState.pending[oldestKey] = nil
                end
            end
            actionState.pending[candidate.dedupeKey] = {
                candidate = { action = candidate.action, a = candidate.a, b = candidate.b,
                    consumesSpace = candidate.consumesSpace == true },
                beforeSig = beforeSig,
                beforeFreeSlots = snapshot.freeSlots,
                beforeOccupiedSlots = snapshot.occupiedSlots,
                beforeInboxCount = snapshot.inboxCount,
                beforeActionSeq = snapshot.actionSeq,
                beforeServerSeq = snapshot.serverSeq,
                count = count or 1,
                attempts = attempts,
                stateKey = candidate.stateKey,
                wakeEpoch = State.eventWakeEpoch or 0,
                signalSerial = State.eventServerSignalSerial or 0,
                deadline = tick() + 1.25,
            }
        end

        local function dispatchCandidate(candidate, count)
            local beforeSig = State.eventCandidateObservedSignature(snapshot, candidate)
            local attempted, remoteOk, transport, remoteError, retryAfter = State.fireEventMergeGrid(
                candidate.action, candidate.a, candidate.b)
            if not attempted then
                if remoteError == "limited" then
                    State.scheduleEventGridStep("limiter", retryAfter)
                end
                return false, remoteError, false
            end
            if Settings.perfDiag then
                State.eventDiag("attempted:" .. tostring(candidate.action),
                    "[EventGrid] " .. tostring(candidate.action) .. " "
                        .. tostring(candidate.a or "") .. (candidate.b and ("," .. tostring(candidate.b)) or "")
                        .. " attempted via " .. tostring(transport), "DEBUG")
            end
            if remoteOk then
                gridPressureCanSend("event", 3, 0.30, true)
                gridRemoteFrameCommit("event")
                rememberDispatch(candidate, beforeSig, count)
                if candidate.action == "Merge" then
                    State.eventNextMergeAt = tick()
                        + State.sharedMergeInterval(Settings.mergeSpeed)
                    State.sharedMergeTurn = "main"
                    State.eventMergeYieldToMain = false
                end
                return true, transport, true
            end
            actionState.transportFailedWakeEpoch = State.eventWakeEpoch or 0
            actionState.failed[candidate.dedupeKey] = {
                sig = candidate.stateKey,
                wakeEpoch = State.eventWakeEpoch or 0,
            }
            if Settings.perfDiag then
                State.eventDiag("transport:" .. tostring(candidate.action),
                    "[EventGrid] " .. tostring(candidate.action) .. " transport error="
                        .. tostring(remoteError), "DEBUG")
            end
            return false, remoteError, true
        end

        if generation ~= (State.eventSchedulerGeneration or 0)
            or State.closed or not Settings.mergeEvent then return end
        if automationPausedForUi() then
            State.eventPendingDeadlineExpired = true
            return
        end
        local firstOk, firstReason, firstAttempted = dispatchCandidate(chosen, 1)
        if not firstAttempted then
            return
        elseif not firstOk then
            return
        end

        -- One visually heavy Event Remote per scheduler step. The server
        -- mutation drives the next revision/step, so eventGridBusy never spans
        -- an interval wait and normal Merge Grid cannot interleave a burst.
        worked = true
    end, debug.traceback)
    if State.eventGridBusyGeneration ~= generation then return false end
    State.eventGridBusy = false
    State.eventGridBusyGeneration = nil
    local wakePending = State.eventWakePending == true
    State.eventWakePending = false
    State.eventPendingRevisionDirty = false
    if wakePending then State.requestEventGridWake("coalesced", true) end
    if worked and not wakePending and not State.closed and Settings.mergeEvent then
        -- Rare recovery if a client build omits the expected OnChange mutation.
        -- Arm one burst-level verification;
        -- any real revision cancels it, so there is no periodic or per-Remote poll.
        local wakeEpoch = State.eventWakeEpoch or 0
        task.delay(0.16, function()
            if not State.closed and State.running and Settings.mergeEvent
                and generation == (State.eventSchedulerGeneration or 0)
                and (State.eventWakeEpoch or 0) == wakeEpoch then
                State.requestEventGridWake("post-burst-verify")
            end
        end)
    end
    if not ok then
        if Settings.perfDiag then
            State.eventDiag("process-error", "[EventGrid] process error: " .. tostring(err), "DEBUG")
        end
        return false
    end
    return worked
end


State.offerAmount = function(value)
    if type(value) == "number" then
        return value
    end
    if type(value) == "string" then
        return tonumber(value)
    end
    if type(value) == "table" then
        return tonumber(value.Amount or value.amount)
    end
    return nil
end

offerPrice = function(offer)
    return State.offerAmount(offer.Price) or State.offerAmount(offer.price)
        or State.offerAmount(offer.Cost) or State.offerAmount(offer.cost)
end

State.offerHasRobuxMarker = function(value, seen, depth)
    local valueType = type(value)
    if valueType == "string" then
        local text = value:lower()
        return text:find("robux", 1, true) ~= nil or text:find("r$", 1, true) ~= nil
    end
    if valueType ~= "table" then
        return false
    end
    if (depth or 0) > 4 then
        return false
    end

    seen = seen or {}
    if seen[value] then
        return false
    end
    seen[value] = true

    for k, v in pairs(value) do
        if State.offerHasRobuxMarker(tostring(k), seen, (depth or 0) + 1)
            or State.offerHasRobuxMarker(v, seen, (depth or 0) + 1) then
            return true
        end
    end
    return false
end

isPaidOffer = function(offer)
    if type(offer) ~= "table" then
        return false
    end
    -- Only classify as paid if there is clear evidence of Robux payment
    -- ProductId/Id/ItemId alone must NOT mean paid

    -- Check for explicit Robux price
    if offer.RobuxPrice ~= nil and tonumber(offer.RobuxPrice) > 0 then
        return true
    end

    -- Check for currency field indicating Robux
    local currency = offer.Currency or offer.currency
    if currency and (currency == "Robux" or tostring(currency):upper() == "ROBUX") then
        return true
    end

    -- GamePass always requires Robux
    if offer.GamePassId ~= nil or offer.GamepassId ~= nil then
        return true
    end

    -- DeveloperProduct only if it has Robux price/currency evidence
    if offer.DeveloperProductId ~= nil or offer.DevProductId ~= nil then
        -- Only classify as paid if there's also Robux price/currency
        if offer.RobuxPrice ~= nil or (currency and (currency == "Robux" or tostring(currency):upper() == "ROBUX")) then
            return true
        end
    end

    -- Check for any explicit field saying Robux
    if offer.RobuxProductId ~= nil then
        return true
    end

    return false
end

isFreeOffer = function(section, offer)
    if type(offer) ~= "table" then
        return false
    end
    -- Do NOT call isPaidOffer first in a way that blocks Daily offers incorrectly

    -- Check for explicit Free flag
    if offer.Free == true or offer.free == true or offer.IsFree == true or offer.isFree == true then
        return true
    end

    -- Check price - 0 should count as free
    local price = offerPrice(offer)
    if price ~= nil then
        return price <= 0
    end

    -- Daily section should count as free unless clearly Robux-paid
    if section == "Daily" then
        return not isPaidOffer(offer)
    end

    return false
end

State.offerRemaining = function(section, offer, merchant)
    local idx = offer.Index or offer.index
    if not idx then
        return 0
    end
    local mi = Data.MerchantInfo
    if not mi then
        mi = safeRequire("Shared", "MerchantInfo")
        Data.MerchantInfo = mi
    end
    local bought = vendorPurchasedCount(section, merchant, mi, idx)
    if mi and mi.GetRemainingStock then
        local ok, rem = pcall(function()
            return mi.GetRemainingStock(offer, bought)
        end)
        if ok and tonumber(rem) then
            return tonumber(rem)
        end
    end
    return math.max(0, tonumber(offer.Stock or offer.stock or 1) - bought)
end

State.merchantWindowKey = function(section, merchant)
    if type(merchant) ~= "table" then
        return "unknown"
    end
    return tostring(merchant[section .. "Start"] or merchant[section .. "start"] or merchant.Start or merchant.start or "unknown")
end

State.merchantOfferKey = function(section, idx, merchant)
    return tostring(section) .. ":" .. tostring(idx) .. ":"
        .. State.merchantWindowKey(section, merchant)
end

buyFreeVendorOffers = function()
    local data = gameData()
    local mi = Data.MerchantInfo
    if not mi or not mi.BuildOffers then
        mi = safeRequire("Shared", "MerchantInfo")
        Data.MerchantInfo = mi
    end

    local ev = Data.Events.BuyVendorOffer
    if not ev then
        local events = Services.ReplicatedStorage:FindFirstChild("Events")
        ev = events
            and (
                events:FindFirstChild("BuyMerchantOffer")
                or events:FindFirstChild("BuyVendorOffer")
                or events:FindFirstChild("PurchaseOffer")
            )
        if ev then
            Data.Events.BuyVendorOffer = ev
        end
    end
    local merchant = data and data.Merchant
    if not ev then
        if not State.warnedMerchantRemoteMissing then
            State.warnedMerchantRemoteMissing = true
            UI.log("Merchant remote missing")
        end
        setVendorAutoFreeStatus(Settings.vendorAutoFree and "failed" or "off")
        return
    end

    if not (merchant and mi and mi.BuildOffers) then
        setVendorAutoFreeStatus(Settings.vendorAutoFree and "scanning" or "off")
        return
    end

    -- FIX: merchant local stock cache init once
    State.vendorLocalConsumed = State.vendorLocalConsumed or {}

    -- OPTIMIZATION: batch refresh and cycle cap to prevent lag
    local needsVendorRefresh = false
    local cyclePurchaseCount = 0
    local maxPurchasesPerCycle = 5
    local freeOfferFound = false
    local freeBoughtCount = 0
    Settings.vendorQuantities = type(Settings.vendorQuantities) == "table" and Settings.vendorQuantities or {}
    State.vendorBuyCounts = type(State.vendorBuyCounts) == "table" and State.vendorBuyCounts or {}

    -- FIX: Check if selected item has valid quantity for manual purchase
    local selectedItemKey = Settings.vendorSelectedItemKey
    local selectedItemQty = selectedItemKey and tonumber(Settings.vendorQuantities[selectedItemKey]) or nil
    local selectedItemValidQty = selectedItemQty and selectedItemQty > 0 and math.floor(selectedItemQty) or nil

    local selectedItemIsNoBox = false
    if selectedItemKey then
        if tostring(selectedItemKey):match("^Daily:") then
            selectedItemIsNoBox = true
        elseif UI.vendorDropdown and type(UI.vendorDropdown.optionMeta) == "table" then
            for _, meta in pairs(UI.vendorDropdown.optionMeta) do
                if meta.key == selectedItemKey and meta.quantityInput == false then
                    selectedItemIsNoBox = true
                    break
                end
            end
        end
    end

    if selectedItemIsNoBox and State.vendorActive and selectedItemKey then
        selectedItemValidQty = 1
    end

    -- FIX: If Start is ON but selected item has no valid quantity, show status and do not purchase
    if State.vendorActive and selectedItemKey and not selectedItemIsNoBox and not selectedItemValidQty then
        setVendorAutoFreeStatus(Settings.vendorAutoFree and "scanning" or "off")
        return
    end

    -- Collect verification tasks to batch them
    local verificationTasks = {}

    for _, section in ipairs({ "Daily", "Flash" }) do
        local sectionStart = merchant[section .. "Start"] or merchant[section .. "start"] or merchant.Start or merchant.start
        local ok, offers = pcall(function()
            return mi.BuildOffers(section, sectionStart)
        end)
        if ok and type(offers) == "table" then
            for _, offer in ipairs(offers) do
                if type(offer) == "table" then
                    local idx = offer.Index or offer.index
                    local key = idx and State.merchantOfferKey(section, idx, merchant)

                    -- FIX: merchant local stock cache effective remaining
                    local serverBought = idx and vendorPurchasedCount(section, merchant, mi, idx) or 0
                    local rawRemaining = idx and State.offerRemaining(section, offer, merchant) or 0
                    local localConsumed = key and reconcileVendorLocalConsumed(key, serverBought) or 0
                    local remaining = math.max(0, rawRemaining - localConsumed)
                    local isPaid = isPaidOffer(offer)
                    local isFree = isFreeOffer(section, offer)
                    if isFree and not isPaid and remaining > 0 then
                        freeOfferFound = true
                    end

                    -- FIX: paid offers clear stale quantity
                    if isPaid and key and Settings.vendorQuantities[key] then
                        Settings.vendorQuantities[key] = nil
                    end

                    -- RULE: Auto-buy Free Items only for no-box free offers
                    local wantsFree = idx and key and Settings.vendorAutoFree and isFree and not isPaid

                    -- RULE: Boxed offers require valid positive quantity AND Start is ON
                    local manualQty = State.vendorActive and key and tonumber(Settings.vendorQuantities[key]) or nil
                    local validManualQty = manualQty and manualQty > 0 and math.floor(manualQty) or nil

                    -- FIX: Fallback to 1 for no-box/Daily selected offers so they can be bought
                    local isNoBox = section == "Daily"
                    if not isNoBox and UI.vendorDropdown and type(UI.vendorDropdown.optionMeta) == "table" then
                        for _, meta in pairs(UI.vendorDropdown.optionMeta) do
                            if meta.key == key and meta.quantityInput == false then
                                isNoBox = true
                                break
                            end
                        end
                    end

                    if isNoBox and State.vendorActive and key == Settings.vendorSelectedItemKey and not isPaid then
                        validManualQty = 1
                    end

                    -- FIX: Cap manual quantity to remaining available stock
                    if validManualQty and remaining and validManualQty > remaining then
                        validManualQty = remaining
                        if not isNoBox then
                            Settings.vendorQuantities[key] = remaining
                        end
                    end

                    -- RULE: Selected item alone does NOT trigger purchase for boxed offers
                    -- ONLY the selected item with its own valid quantity can be bought when Start is ON
                    local wantsSelected = idx and key
                        and State.vendorActive
                        and section ~= "Daily"
                        and Settings.vendorSelectedItemKey == key
                        and validManualQty ~= nil
                        and validManualQty > 0
                        and not isPaid

                    -- RULE: Daily selected offer buy once when selected and Start is ON (no quantity box)
                    local isDailyManualSelect = idx and key
                        and State.vendorActive
                        and section == "Daily"
                        and not isPaid
                        and Settings.vendorSelectedItemKey == key

                    if idx and key and remaining > 0 then
                        local boughtCount = key and math.max(tonumber(State.vendorBuyCounts[key]) or 0, serverBought) or 0

                        -- FIX: when user changes quantity, reset all tracking for that item
                        local currentLocalConsumed = key and reconcileVendorLocalConsumed(key, serverBought) or 0
                        local shouldReset = false

                        if manualQty and boughtCount > 0 then
                            shouldReset = true
                        elseif currentLocalConsumed >= remaining then
                            shouldReset = true
                        end

                        if shouldReset then
                            State.vendorBuyCounts[key] = 0
                            setVendorLocalConsumed(key, 0)
                            boughtCount = 0
                        end

                        -- OPTIMIZATION: hard cap per cycle to prevent lag
                        if cyclePurchaseCount >= maxPurchasesPerCycle then
                            break
                        end

                        -- Auto-free offers: buy exactly once per key/window (no-box only)
                        if wantsFree and boughtCount < 1 then
                            local beforeBought = vendorPurchasedCount(section, merchant, mi, idx)
                            local beforeRemaining = State.offerRemaining(section, offer, merchant)

                            local limiterKey = "MerchantFree:" .. key .. ":" .. tostring(boughtCount + 1)
                            local okFire = fireEvent(ev, limiterKey, 0.05, section, idx)

                            if okFire then
                                cyclePurchaseCount = cyclePurchaseCount + 1
                                needsVendorRefresh = true
                                freeBoughtCount = freeBoughtCount + 1
                                UI.bumpActionCounter("merchant", 1)

                                -- Batch verification task
                                table.insert(verificationTasks, {
                                    key = key,
                                    section = section,
                                    idx = idx,
                                    offer = offer,
                                    beforeBought = beforeBought,
                                    beforeRemaining = beforeRemaining,
                                    boughtCount = boughtCount,
                                    type = "free"
                                })
                            end

                        -- Daily manual-select: buy exactly once (no-box only)
                        elseif isDailyManualSelect and boughtCount < 1 then
                            local beforeBought = vendorPurchasedCount(section, merchant, mi, idx)
                            local beforeRemaining = State.offerRemaining(section, offer, merchant)

                            local limiterKey = "MerchantDaily:" .. key .. ":" .. tostring(boughtCount + 1)
                            local okFire = fireEvent(ev, limiterKey, 0.05, section, idx)

                            if okFire then
                                cyclePurchaseCount = cyclePurchaseCount + 1
                                needsVendorRefresh = true
                                UI.bumpActionCounter("merchant", 1)

                                -- Batch verification task
                                table.insert(verificationTasks, {
                                    key = key,
                                    section = section,
                                    idx = idx,
                                    offer = offer,
                                    beforeBought = beforeBought,
                                    beforeRemaining = beforeRemaining,
                                    type = "daily"
                                })
                            end

                        -- Flash manual qty: buy exactly validManualQty times (boxed offers)
                        elseif wantsSelected then
                            local targetPurchases = math.min(validManualQty, maxPurchasesPerCycle - cyclePurchaseCount)
                            local initialBought = vendorPurchasedCount(section, merchant, mi, idx)
                            local initialRemaining = State.offerRemaining(section, offer, merchant)

                            local firedCount = 0
                            for purchaseNum = 1, targetPurchases do
                                if rawRemaining - purchaseNum + 1 <= 0 then
                                    break
                                end

                                local limiterKey = "MerchantSelected:" .. key .. ":" .. tostring(purchaseNum)
                                local okFire = fireEvent(ev, limiterKey, 0.05, section, idx)
                                if okFire then
                                    firedCount = firedCount + 1
                                    cyclePurchaseCount = cyclePurchaseCount + 1
                                    UI.bumpActionCounter("merchant", 1)
                                else
                                    break
                                end

                                -- OPTIMIZATION: hard cap per cycle
                                if cyclePurchaseCount >= maxPurchasesPerCycle then
                                    break
                                end
                            end

                            if firedCount > 0 then
                                needsVendorRefresh = true

                                -- Batch verification task
                                table.insert(verificationTasks, {
                                    key = key,
                                    section = section,
                                    idx = idx,
                                    offer = offer,
                                    initialBought = initialBought,
                                    initialRemaining = initialRemaining,
                                    firedCount = firedCount,
                                    targetPurchases = targetPurchases,
                                    type = "manual"
                                })
                            end
                        end
                    end
                end
            end
        end
    end

    -- OPTIMIZATION: Process all verification tasks in one batch
    if #verificationTasks > 0 then
        task.defer(function()
            task.wait(0.25)
            local freshData = gameData()
            local freshMerchant = freshData and freshData.Merchant

            for _, taskData in ipairs(verificationTasks) do
                if taskData.type == "free" then
                    local afterBought = freshMerchant and vendorPurchasedCount(taskData.section, freshMerchant, mi, taskData.idx) or taskData.beforeBought
                    local afterRemaining = freshMerchant
                        and State.offerRemaining(taskData.section, taskData.offer, freshMerchant)
                        or taskData.beforeRemaining

                    local purchaseConfirmed = (afterBought > taskData.beforeBought) or (afterRemaining < taskData.beforeRemaining)
                    if purchaseConfirmed then
                        State.vendorBuyCounts[taskData.key] = taskData.boughtCount + 1
                        addVendorLocalConsumed(taskData.key, 1)
                        UI.log("[Merchant] free purchase confirmed " .. tostring(taskData.key), "Merchant")
                    end

                elseif taskData.type == "daily" then
                    local afterBought = freshMerchant and vendorPurchasedCount(taskData.section, freshMerchant, mi, taskData.idx) or taskData.beforeBought
                    local afterRemaining = freshMerchant
                        and State.offerRemaining(taskData.section, taskData.offer, freshMerchant)
                        or taskData.beforeRemaining

                    local purchaseConfirmed = (afterBought > taskData.beforeBought) or (afterRemaining < taskData.beforeRemaining)
                    if purchaseConfirmed then
                        Settings.vendorSelectedItemKey = nil
                        UI.log("[Merchant] purchase confirmed " .. tostring(taskData.key), "Merchant")
                    end

                elseif taskData.type == "manual" then
                    local finalBought = freshMerchant and vendorPurchasedCount(taskData.section, freshMerchant, mi, taskData.idx) or taskData.initialBought
                    local finalRemaining = freshMerchant
                        and State.offerRemaining(taskData.section, taskData.offer, freshMerchant)
                        or taskData.initialRemaining

                    local boughtDiff = finalBought - taskData.initialBought
                    local remainingDiff = taskData.initialRemaining - finalRemaining
                    local confirmedCount = math.max(boughtDiff, remainingDiff)
                    confirmedCount = math.min(confirmedCount, taskData.firedCount)

                    if confirmedCount > 0 then
                        State.vendorBuyCounts[taskData.key] = taskData.initialBought + confirmedCount
                        for _ = 1, confirmedCount do
                            addVendorLocalConsumed(taskData.key, 1)
                        end
                        UI.log("[Merchant] purchase confirmed x" .. tostring(confirmedCount)
                            .. " " .. tostring(taskData.key), "Merchant")

                        if confirmedCount >= taskData.targetPurchases and taskData.key then
                            Settings.vendorQuantities[taskData.key] = nil
                        elseif confirmedCount < taskData.targetPurchases and taskData.key then
                            local remainingQty = taskData.targetPurchases - confirmedCount
                            Settings.vendorQuantities[taskData.key] = remainingQty
                        end
                    end
                end
            end

            -- OPTIMIZATION: Single refresh after all verifications complete
            if needsVendorRefresh then
                scheduleVendorDropdownRefresh(0.25)
            end
        end)
    end

    -- Status reflects ONLY Auto-buy Free Items (never the manual Start/Stop buyer).
    if not Settings.vendorAutoFree then
        setVendorAutoFreeStatus("off")
    elseif freeBoughtCount > 0 then
        setVendorAutoFreeStatus("bought")
    elseif freeOfferFound then
        setVendorAutoFreeStatus("free")
    else
        setVendorAutoFreeStatus("none")
    end
end

function updateAntiAfk()
    if Settings.antiAfk and not State.afkConn then
        -- Disable stock idle reporters when the executor permits restoration.
        local disabledConns = {}
        local gc = getconnections or get_signal_cons
        if type(gc) == "function" and player and player.Idled then
            pcall(function()
                for _, conn in ipairs(gc(player.Idled) or {}) do
                    local okDis = pcall(function()
                        conn:Disable()
                    end)
                    if okDis then
                        disabledConns[#disabledConns + 1] = conn
                    end
                end
            end)
        end
        State.afkDisabledConns = disabledConns

        -- A sparse input pulse backs up the disabled idle reporters.
        local function pulse()
            if tick() - State.lastAfk < 20 then
                return
            end
            State.lastAfk = tick()
            pcall(function()
                local vu = game:GetService("VirtualUser")
                vu:CaptureController()
                vu:Button2Down(
                    Vector2.new(0, 0),
                    Services.Workspace.CurrentCamera and Services.Workspace.CurrentCamera.CFrame or CFrame.new()
                )
                task.wait(0.05)
                vu:Button2Up(
                    Vector2.new(0, 0),
                    Services.Workspace.CurrentCamera and Services.Workspace.CurrentCamera.CFrame or CFrame.new()
                )
            end)
        end
        if player and player.Idled then
            State.afkConn = player.Idled:Connect(pulse)
        else
            State.afkConn = { Disconnect = function() end }
        end
        local token = {}
        State.afkToken = token
        State.afkPulseTask = task.spawn(function()
            while State.running and Settings.antiAfk and State.afkToken == token do
                task.wait(480)
                if State.running and Settings.antiAfk and State.afkToken == token then
                    pulse()
                end
            end
        end)
        UI.log(#disabledConns > 0
            and ("[AntiAFK] armed: " .. #disabledConns .. " idle reporters disabled + pulse every 8min")
            or "[AntiAFK] armed: VirtualUser pulse every 8min (getconnections unavailable)", "AntiAFK")
    elseif not Settings.antiAfk and State.afkConn then
        State.afkToken = nil
        if State.afkPulseTask then
            pcall(task.cancel, State.afkPulseTask)
            State.afkPulseTask = nil
        end
        State.afkConn:Disconnect()
        State.afkConn = nil
        local disabledConns = State.afkDisabledConns
        State.afkDisabledConns = nil
        if disabledConns then
            for _, conn in ipairs(disabledConns) do
                pcall(function()
                    conn:Enable()
                end)
            end
        end
        UI.log("[AntiAFK] disarmed", "AntiAFK")
    end
end

State.resolveBuildHoldRemote = function()
    if Data.Events.BuildHold and Data.Events.BuildHold.Parent then return Data.Events.BuildHold end
    if not State.buildHoldWatchArmed then
        State.buildHoldWatchArmed = true
        UI.trackConnection(Services.ReplicatedStorage.DescendantAdded:Connect(function(obj)
            if obj.Name == "BuildHold" and obj:IsA("RemoteEvent") then
                Data.Events.BuildHold, State.buildHoldResolved = obj, true
            end
        end))
        UI.trackConnection(Services.ReplicatedStorage.DescendantRemoving:Connect(function(obj)
            if Data.Events.BuildHold == obj then Data.Events.BuildHold, State.buildHoldResolved = nil, false end
        end))
    end
    if State.buildHoldResolved then return nil end
    local ev = Services.ReplicatedStorage:FindFirstChild("Events") and Services.ReplicatedStorage.Events:FindFirstChild("BuildHold")
    if not ev then
        ev = Services.ReplicatedStorage:FindFirstChild("RemoteEvents") and Services.ReplicatedStorage.RemoteEvents:FindFirstChild("BuildHold")
    end
    if not ev then
        ev = Services.ReplicatedStorage:FindFirstChild("BuildHold", true)
    end
    if ev and not ev:IsA("RemoteEvent") then ev = nil end
    if ev then
        Data.Events.BuildHold = ev
    end
    State.buildHoldResolved = true
    return ev
end

State.fireBuildHold = function(target, holding)
    local ev = State.resolveBuildHoldRemote()
    if not ev then return false end
    local key = "BuildHold:" .. tostring(target) .. ":" .. tostring(holding)
    if not canFire(key, 0.4) then return false end

    local ok = pcall(function()
        ev:FireServer(target, holding)
    end)

    return ok
end

State.releaseBuildHold = function()
    if State.currentBuild then State.fireBuildHold(State.currentBuild, false) end
    State.currentBuild = nil
    State.buildHolding = false
    State.buildHoldProgress = nil
end

State.buildCategory = function(name, cfg, obj, plot)
    local function classifyText(value)
        local text = type(value) == "string" and value:lower() or ""
        if text:find("outside", 1, true) or text:find("outdoor", 1, true)
            or text:find("farm", 1, true) or text:find("garden", 1, true) then
            return "Outside"
        end
        if text:find("inside", 1, true) or text:find("interior", 1, true)
            or text:find("shop", 1, true) then
            return "Inside"
        end
        return nil
    end
    for _, key in ipairs({ "Category", "Group", "Area" }) do
        local category = type(cfg) == "table" and classifyText(cfg[key]) or nil
        if category then return category, "config." .. key end
    end
    local node, hops = obj, 0
    while node and node ~= plot and hops < 4 do
        for _, key in ipairs({ "Category", "Group", "Area" }) do
            local ok, value = pcall(function() return node:GetAttribute(key) end)
            local category = ok and classifyText(value) or nil
            if category then return category, "attribute." .. key end
        end
        node, hops = node.Parent, hops + 1
    end
    local rewardText = ""
    if type(cfg) == "table" and type(cfg.Rewards) == "table" then
        local parts = {}
        for key, value in pairs(cfg.Rewards) do
            parts[#parts + 1] = tostring(key)
            if type(value) == "table" then
                parts[#parts + 1] = tostring(value.Id or value.Type or value.Name or "")
            else
                parts[#parts + 1] = tostring(value)
            end
        end
        rewardText = table.concat(parts, " "):lower()
    end
    if rewardText:find("seed", 1, true) or rewardText:find("egg", 1, true)
        or rewardText:find("petslot", 1, true) then
        return "Outside", "config.Rewards"
    end
    name = tostring(name or "")
    if name:match("^Planter%d+$") or name:match("^PetHouse%d+$") then
        return "Outside", "verified-family"
    end
    if name:match("^Wall%d+$") or name:match("^Ceiling%d+$")
        or name:match("^Roof%d+$") or name:match("^Stairs%d+$")
        or name == "FrontDoor" or name == "BackDoor" or name == "Awning" then
        return "Inside", "verified-family"
    end
    State.buildUnknownDiagSeen = State.buildUnknownDiagSeen or {}
    if not State.buildUnknownDiagSeen[name] and (State.buildUnknownDiagCount or 0) < 12 then
        State.buildUnknownDiagSeen[name] = true
        State.buildUnknownDiagCount = (State.buildUnknownDiagCount or 0) + 1
        UI.log("[Build] unclassified piece=" .. name .. "; Balanced order retained", "Build", "WARN")
    end
    return nil, "unclassified"
end

State.buildDependencyNames = function(cfg)
    local result, seen = {}, {}
    local value = type(cfg) == "table" and cfg.UnlockedBy or nil
    local function add(candidate)
        if type(candidate) == "table" then
            candidate = candidate.Id or candidate.Name or candidate.Piece or candidate[1]
        end
        if candidate ~= nil then
            candidate = tostring(candidate)
            if candidate ~= "" and not seen[candidate] then
                seen[candidate] = true
                result[#result + 1] = candidate
            end
        end
    end
    if type(value) == "table" then
        for key, entry in pairs(value) do
            if type(key) == "number" then
                add(entry)
            elseif entry == true then
                add(key)
            else
                add(entry)
            end
        end
    else
        add(value)
    end
    return result
end

State.collectBuildCandidates = function(plot, buildable)
    local pieces = type(Data.BuildConfig) == "table" and Data.BuildConfig.Pieces or nil
    local data = gameData()
    local progressTable = data and data.Plot and data.Plot.Buildable or {}
    local candidates, byName = {}, {}
    if type(pieces) ~= "table" or not buildable then
        return candidates, byName, pieces or {}, progressTable
    end
    for ordinal, obj in ipairs(buildable:GetChildren()) do
        if obj:IsA("Model") or obj:IsA("BasePart") then
            local cfg = pieces[obj.Name]
            local cost = type(cfg) == "table" and tonumber(cfg.Cost) or nil
            local progress = tonumber(progressTable[obj.Name]) or 0
            if cfg and not cfg.Disabled and cost and cost > 0 and progress < cost then
                local category, categoryReason = State.buildCategory(obj.Name, cfg, obj, plot)
                local record = {
                    name = obj.Name,
                    object = obj,
                    cfg = cfg,
                    cost = cost,
                    progress = progress,
                    ordinal = ordinal,
                    category = category,
                    categoryReason = categoryReason,
                }
                candidates[#candidates + 1] = record
                byName[record.name] = record
            end
        end
    end
    return candidates, byName, pieces, progressTable
end

State.resolveBuildPrerequisite = function(record, byName, pieces, progressTable, visiting)
    if not record then return nil, "candidate-missing" end
    visiting = visiting or {}
    if visiting[record.name] then return nil, "dependency-cycle:" .. record.name end
    visiting[record.name] = true
    for _, dependency in ipairs(State.buildDependencyNames(record.cfg)) do
        local dependencyCfg = pieces[dependency]
        local dependencyCost = type(dependencyCfg) == "table" and tonumber(dependencyCfg.Cost) or nil
        local dependencyProgress = tonumber(progressTable[dependency]) or 0
        if dependencyCost and dependencyCost > 0 and dependencyProgress < dependencyCost then
            local dependencyRecord = byName[dependency]
            if not dependencyCfg or dependencyCfg.Disabled or not dependencyRecord then
                visiting[record.name] = nil
                return nil, "dependency-unavailable:" .. dependency
            end
            local resolved, reason = State.resolveBuildPrerequisite(
                dependencyRecord, byName, pieces, progressTable, visiting)
            visiting[record.name] = nil
            return resolved, reason
        end
    end
    visiting[record.name] = nil
    return record, "ready"
end

processBuild = function()
    if not Settings.constructBuilding then
        if State.currentBuild or State.buildHolding then State.releaseBuildHold() end
        return
    end
    local ev = State.resolveBuildHoldRemote()
    if not ev then
        if not State.warnedBuildHoldMissing then
            State.warnedBuildHoldMissing = true
            UI.log("BuildHold remote missing")
        end
        return
    end

    local plots = Services.Workspace:FindFirstChild("PlayerPlots")
    local plot = plots and player and plots:FindFirstChild("Plot_" .. tostring(player.UserId))
    if not plot then
        return
    end
    local buildable = plot:FindFirstChild("Buildable") or plot:FindFirstChild("Buildables") or plot:FindFirstChild("Buildings")
    local candidates, byName, pieces, progressTable =
        State.collectBuildCandidates(plot, buildable)
    local priority = Settings.buildPriority or "Balanced"
    local targetRecord, blockedReason
    local function choose(category)
        for _, candidate in ipairs(candidates) do
            if category == nil or candidate.category == category then
                local resolved, reason = State.resolveBuildPrerequisite(
                    candidate, byName, pieces, progressTable)
                if resolved then return resolved end
                blockedReason = reason or blockedReason
            end
        end
        return nil
    end
    if priority == "Inside" or priority == "Outside" then
        targetRecord = choose(priority)
    end
    targetRecord = targetRecord or choose(nil)
    if not targetRecord and blockedReason
        and blockedReason ~= State.buildBlockedReason
        and (State.buildBlockedDiagCount or 0) < 12 then
        State.buildBlockedReason = blockedReason
        State.buildBlockedDiagCount = (State.buildBlockedDiagCount or 0) + 1
        UI.log("[Build] blocked " .. tostring(blockedReason), "Build", "WARN")
    end
    local target = targetRecord and targetRecord.name or nil
    local targetProgress = targetRecord and targetRecord.progress or nil

    if target then
        if State.currentBuild and State.currentBuild ~= target then
            State.fireBuildHold(State.currentBuild, false)
            State.buildHolding = false
        end
        local isNewTarget = State.currentBuild ~= target
        State.currentBuild = target

        local coins = coinsKnownValue()
        local canAfford = (coins == nil) or coins > 0   -- unknown coins -> don't block

        if not canAfford then
            if State.buildHolding then                    -- known 0 coins: release once, stop holding
                State.fireBuildHold(target, false)
                State.buildHolding = false
            end
        elseif isNewTarget or not State.buildHolding or targetProgress ~= State.buildHoldProgress then
            local fired = State.fireBuildHold(target, true)
            State.buildHolding = fired == true
            if fired then
                State.buildHoldProgress = targetProgress  -- retry unchanged progress after a local send failure
            end
        end
    elseif State.currentBuild then
        State.fireBuildHold(State.currentBuild, false)
        State.currentBuild = nil
        State.buildHolding = false
        State.buildHoldProgress = nil
    end
end

-- One shared, bounded UI classification pass supplies both Spin and Obby. Button
-- action text is evaluated separately from its panel context so a navigation
-- button named only "Spin" cannot prove claimability.
State.uiFullyVisible = function(obj)
    local node, hops = obj, 0
    while node and hops < 16 do
        if node:IsA("GuiObject") and node.Visible == false then return false end
        if node:IsA("ScreenGui") then return node.Enabled ~= false end
        node, hops = node.Parent, hops + 1
    end
    return false
end

State.timeEvidence = function(value)
    if type(value) == "table" then
        value = caseValue(value, "EndsAt") or caseValue(value, "EndAt")
            or caseValue(value, "Remaining") or caseValue(value, "TimeLeft")
            or caseValue(value, "Seconds") or caseValue(value, "Value")
    end
    local n = tonumber(value)
    if n then
        if n > 100000000000 then n = n / 1000 end
        if n > 1400000000 then return n - os.time(), "epoch", tostring(math.floor(n)) end
        return n, "remaining", nil
    end
    if type(value) ~= "string" then return nil end
    local s = value:upper():match("^%s*(.-)%s*$")
    local h, m, sec = s:match("^(%d+)%s*:%s*(%d+)%s*:%s*(%d+)$")
    if h then return tonumber(h) * 3600 + tonumber(m) * 60 + tonumber(sec), "remaining", nil end
    m, sec = s:match("^(%d+)%s*:%s*(%d+)$")
    if m then return tonumber(m) * 60 + tonumber(sec), "remaining", nil end
    local total, matched = 0, false
    for amount, unit in s:gmatch("(%d+)%s*([HMS])") do
        matched = true
        total = total + tonumber(amount) * (unit == "H" and 3600 or (unit == "M" and 60 or 1))
    end
    if matched then return total, "remaining", nil end
    return nil
end

State.uiTimerRemaining = function(text)
    text = tostring(text or ""):upper()
    local h, m, sec = text:match("(%d+)%s*:%s*(%d+)%s*:%s*(%d+)")
    if h then return tonumber(h) * 3600 + tonumber(m) * 60 + tonumber(sec) end
    m, sec = text:match("(%d+)%s*:%s*(%d+)")
    if m then return tonumber(m) * 60 + tonumber(sec) end
    local total, matched = 0, false
    for amount, unit in text:gmatch("(%d+)%s*([HMS])%f[%A]") do
        matched = true
        total = total + tonumber(amount) * (unit == "H" and 3600 or (unit == "M" and 60 or 1))
    end
    return matched and total or nil
end

State.uiButtonContext = function(btn, tokens)
    local buttonText = compactButtonText(btn):upper():gsub("%s", "")
    local node, branch = btn and btn.Parent, btn
    local fallbackText, fallbackRoot = "", nil
    for _ = 1, 5 do
        if not node or node:IsA("ScreenGui") then break end
        local parts, visited = {}, 0
        for _, child in ipairs(node:GetChildren()) do
            if child ~= branch and visited < 40 then
                visited = visited + 1
                if child:IsA("TextLabel") or child:IsA("TextButton") then parts[#parts + 1] = child.Text or "" end
                local grandchildren = child:GetChildren()
                for i = 1, math.min(#grandchildren, 12) do
                    local grandchild = grandchildren[i]
                    if grandchild:IsA("TextLabel") or grandchild:IsA("TextButton") then
                        parts[#parts + 1] = grandchild.Text or ""
                    end
                end
            end
        end
        local contentRaw = table.concat(parts, " "):upper()
        local raw = (tostring(node.Name or "") .. " " .. contentRaw):upper()
        for _, token in ipairs(tokens or {}) do
            if contentRaw:find(token, 1, true) then return buttonText, raw, node end
            if raw:find(token, 1, true) then fallbackText, fallbackRoot = raw, node end
        end
        branch, node = node, node.Parent
    end
    return buttonText, fallbackText, fallbackRoot
end

State.uiTextBlocked = function(text)
    text = tostring(text or ""):upper()
    if text:match("%f[%a]LOCKED%f[%A]") or text:match("%f[%a]DISABLED%f[%A]")
        or text:match("%f[%a]UNAVAILABLE%f[%A]") or text:match("%f[%a]COOLDOWN%f[%A]")
        or text:match("%f[%a]COUNTDOWN%f[%A]") or text:match("%f[%a]WAIT%f[%A]")
        or text:match("%f[%a]CLAIMED%f[%A]") or text:match("%f[%a]TOMORROW%f[%A]")
        or text:find("NOT AVAILABLE", 1, true)
        or text:find("COMING SOON", 1, true) then return true end
    local remaining = State.uiTimerRemaining(text)
    return remaining ~= nil and remaining > 0
end

State.uiPanelExcluded = function(root, text)
    text = tostring(text or ""):upper()
    local node = root
    for _ = 1, 2 do
        if not node or node:IsA("ScreenGui") then break end
        text = text .. " " .. tostring(node.Name or ""):upper()
        node = node.Parent
    end
    for _, word in ipairs({ "MERCHANT", "VENDOR", "SHOP", "STORE", "OFFER", "BUNDLE" }) do
        if text:match("%f[%a]" .. word .. "%f[%A]") then return true end
    end
    return false
end

State.uiActionCommand = function(text, commands, withDifficulty)
    text = tostring(text or ""):upper():gsub("[^%w]", "")
    for _, command in ipairs(commands) do
        if text == command or text == command .. "NOW" then return true end
        for _, suffix in ipairs({ "REWARD", "FREE", "SPIN", "OBBY", "COURSE" }) do
            if text == command .. suffix then return true end
        end
        if withDifficulty then
            for _, difficulty in ipairs(obbyDifficultyChoices()) do
                local upperDifficulty = difficulty:upper()
                if text == command .. upperDifficulty or text == upperDifficulty .. command then return true end
            end
        end
    end
    return false
end

State.uiCompactBlocked = function(text)
    text = tostring(text or ""):upper():gsub("[^%w]", "")
    if text:find("UNLOCKED", 1, true) then text = text:gsub("UNLOCKED", "") end
    return text:find("LOCKED", 1, true) ~= nil or text:find("DISABLED", 1, true) ~= nil
        or text:find("UNAVAILABLE", 1, true) ~= nil or text:find("COOLDOWN", 1, true) ~= nil
        or text:find("COUNTDOWN", 1, true) ~= nil or text:find("WAIT", 1, true) ~= nil
end

State.spinButtonEvidence = function(btn)
    if not (btn and btn.Parent) then return "UNKNOWN", "ui.button-missing" end
    local buttonText, panelText, root = State.uiButtonContext(btn, { "SPIN", "WHEEL" })
    if not root then return "UNKNOWN", "ui.spin-context-missing" end
    if State.uiPanelExcluded(root, panelText) then return "UNKNOWN", "ui.excluded-panel" end
    if not btn.Visible or btn.Active == false or not State.uiFullyVisible(btn) then
        return "BLOCKED", "ui.button-disabled-or-hidden"
    end
    local combined = panelText .. " " .. buttonText
    if State.uiTextBlocked(combined) then
        local remaining = State.uiTimerRemaining(combined)
        if remaining and remaining > 0 and State.scheduleSpinClockWake then
            State.scheduleSpinClockWake(remaining, "ui")
        end
        if combined:match("%f[%a]CLAIMED%f[%A]") then return "BLOCKED", "ui.claimed" end
        if combined:match("%f[%a]COOLDOWN%f[%A]") or combined:match("%f[%a]COUNTDOWN%f[%A]")
            or combined:match("%f[%a]TOMORROW%f[%A]") or remaining then
            return "BLOCKED", "ui.cooldown"
        end
        if combined:match("%f[%a]WAIT%f[%A]") then return "BLOCKED", "ui.wait" end
        return "BLOCKED", "ui.blocked"
    end
    local action = buttonText:find("SPIN", 1, true) or buttonText:find("FREE", 1, true)
        or buttonText:find("CLAIM", 1, true)
    if action then return "READY", "ui.real-spin-button" end
    return "UNKNOWN", "ui.not-spin-action"
end

State.obbyButtonEvidence = function(btn)
    if not (btn and btn.Parent and btn.Visible and btn.Active ~= false and State.uiFullyVisible(btn)) then return nil end
    local buttonText, panelText, root = State.uiButtonContext(btn, { "OBBY", "OBSTACLE", "PARKOUR", "COURSE" })
    if not root then return nil end
    if State.uiPanelExcluded(root, panelText) then return nil end
    local combined = panelText .. " " .. buttonText
    local globalText = panelText
    for _, difficulty in ipairs(obbyDifficultyChoices()) do
        difficulty = difficulty:upper()
        for _, stateWord in ipairs({ "LOCKED", "DISABLED", "UNAVAILABLE" }) do
            globalText = globalText:gsub(difficulty .. "%s+" .. stateWord, "")
            globalText = globalText:gsub(stateWord .. "%s+" .. difficulty, "")
        end
    end
    local globalBlocked = State.uiTextBlocked(globalText)
        or globalText:match("%f[%a]RUNNING%f[%A]") or globalText:find("IN PROGRESS", 1, true)
        or globalText:match("%f[%a]STARTED%f[%A]")
    local blocked = globalBlocked or State.uiCompactBlocked(buttonText)
    local action = State.uiActionCommand(buttonText, { "START", "PLAY", "ENTER", "BEGIN" }, true)
    local difficulties = {}
    for _, difficulty in ipairs(obbyDifficultyChoices()) do
        if buttonText:find(difficulty:upper(), 1, true) then difficulties[difficulty] = true end
    end
    return root, blocked, action and true or false, difficulties, buttonText, globalBlocked and true or false
end

State.uiInstanceKey = function(instance)
    State.uiInstanceIds = State.uiInstanceIds or setmetatable({}, { __mode = "k" })
    local id = instance and State.uiInstanceIds[instance]
    if instance and not id then
        State.uiInstanceIdNext = (State.uiInstanceIdNext or 0) + 1
        id = State.uiInstanceIdNext
        State.uiInstanceIds[instance] = id
    end
    return tostring(id or "nil")
end



State.refreshObbyUiSnapshot = function(force)
    local cache = getFeatureUiCache and getFeatureUiCache("obby", force) or nil
    local snapshot = { state = "UNKNOWN", reason = "obby-ui-root-missing", signature = "none",
        difficulties = {}, difficultyReasons = {}, difficultyButtons = {}, epoch = 0 }
    for _, btn in ipairs((cache and cache.buttons) or {}) do
        if btn and btn.Parent then
            local root, blocked, action, difficulties, buttonText, globalBlocked = State.obbyButtonEvidence(btn)
            if root then
                snapshot.root = snapshot.root or root
                if globalBlocked then snapshot.state, snapshot.reason = "COOLDOWN", "ui.blocked" end
                for difficulty in pairs(difficulties or {}) do
                    if not blocked then
                        snapshot.difficulties[difficulty] = true
                        snapshot.difficultyReasons[difficulty] = "ui." .. difficulty
                        snapshot.difficultyButtons[difficulty] = btn
                    end
                end
                if action and not blocked and snapshot.state ~= "COOLDOWN" then
                    snapshot.state, snapshot.reason, snapshot.button, snapshot.buttonText =
                        "READY", "ui.start-action", btn, buttonText
                end
            end
        end
    end
    if snapshot.button then
        snapshot.signature = table.concat({ State.uiInstanceKey(snapshot.button), tostring(snapshot.buttonText),
            tostring(snapshot.button.Visible), tostring(snapshot.button.Active) }, "|")
    elseif snapshot.root then snapshot.signature = State.uiInstanceKey(snapshot.root) .. "|" .. snapshot.state end
    if snapshot.signature ~= State.obbyUiIdentity then
        State.obbyUiIdentity, State.obbyUiEpoch = snapshot.signature, (State.obbyUiEpoch or 0) + 1
    end
    snapshot.epoch = State.obbyUiEpoch or 0
    return snapshot
end

State.obbyKeyLike = function(key)
    local k = tostring(key or ""):lower()
    return k:find("obb", 1, true) or k:find("obstacle", 1, true)
        or k:find("parkour", 1, true) or k:find("course", 1, true)
end

State.obbyNodeShape = function(node)
    if type(node) ~= "table" then return "nil" end
    local parts = {}
    for _, key in ipairs({ "CanStart", "Ready", "Available", "Running", "InProgress",
        "Cooldown", "Countdown", "Difficulties", "AvailableDifficulties", "StartObby",
        "LastSummonedStart", "LastSummoned", "History" }) do
        if caseValue(node, key) ~= nil then parts[#parts + 1] = key end
    end
    return table.concat(parts, ",")
end

State.obbyFindNode = function(data)
    data = data or gameData()
    if type(data) ~= "table" then return nil end
    if type(Data.ObbyInfo) == "table" and Data.LocalData and Data.LocalData.DataReplica
        and Data.LocalData.DataReplica.Data == data then
        if type(data.Obbies) == "table" then return data.Obbies, "Obbies" end
        if data.Obbies == nil then return { LastSummonedStart = 0, History = {} }, "Obbies" end
    end
    local cached = State.obbyNodeCache
    if cached and cached.root == data and cached.owner and cached.owner[cached.key] == cached.node
        and cached.shape == State.obbyNodeShape(cached.node) then return cached.node, cached.path end
    local best, bestScore
    local function consider(owner, key, node, path)
        if type(node) ~= "table" then return end
        local leaf = tostring(path):match("[^%.]+$"):lower()
        if leaf:find("config", 1, true) or leaf:find("stats", 1, true)
            or leaf:find("progress", 1, true) or leaf:find("history", 1, true)
            or leaf:find("template", 1, true) then return end
        local nameLinked = State.obbyKeyLike(path) and true or false
        local score = nameLinked and 8 or 0
        for _, field in ipairs({ "CanStart", "Ready", "Available" }) do if caseValue(node, field) ~= nil then score = score + 18 end end
        for _, field in ipairs({ "Running", "InProgress", "Active", "Cooldown", "Countdown" }) do
            if caseValue(node, field) ~= nil then score = score + 10 end
        end
        for _, field in ipairs({ "Difficulties", "AvailableDifficulties", "UnlockedDifficulties", "Modes" }) do
            if type(caseValue(node, field)) == "table" then score = score + 16 end
        end
        local hasStartRef = caseValue(node, "StartObby") ~= nil
        local nativeObbies = caseValue(node, "LastSummonedStart") ~= nil
            or caseValue(node, "LastSummoned") ~= nil or type(caseValue(node, "History")) == "table"
        local hasDifficultySchema = type(caseValue(node, "Difficulties")) == "table"
            or type(caseValue(node, "AvailableDifficulties")) == "table"
        if hasStartRef then score = score + 25 end
        if nameLinked and nativeObbies then score = score + 30 end
        local correlated = nameLinked or hasStartRef or caseValue(node, "ObbyId") ~= nil
            or (hasDifficultySchema and (caseValue(node, "CanStart") ~= nil
                or caseValue(node, "Running") ~= nil or caseValue(node, "Ready") ~= nil))
        if correlated and score >= 18 and (not bestScore or score > bestScore
            or (score == bestScore and tostring(path) < tostring(best.path))) then
            best, bestScore = { root = data, owner = owner, key = key, node = node, path = path }, score
        end
    end
    for key, value in pairs(data) do
        consider(data, key, value, tostring(key))
        local low = tostring(key):lower()
        if type(value) == "table" and (low:find("event", 1, true) or low:find("reward", 1, true)
            or low:find("activity", 1, true) or low:find("minigame", 1, true)) then
            local n = 0
            for childKey, child in pairs(value) do
                n = n + 1
                if n > 100 then break end
                consider(value, childKey, child, tostring(key) .. "." .. tostring(childKey))
            end
        end
    end
    if best then
        best.shape = State.obbyNodeShape(best.node)
        State.obbyNodeCache = best
        return best.node, best.path
    end
    State.obbyNodeCache = nil
    return nil
end

State.obbyCooldownRemaining = function(node)
    if type(node) ~= "table" then return nil end
    for _, key in ipairs({ "Countdown", "Cooldown", "CooldownLeft", "CooldownRemaining",
        "TimeLeft", "TimeRemaining", "SecondsLeft", "SecondsRemaining", "Remaining" }) do
        local value = caseValue(node, key)
        if value == true then return math.huge, key end
        local remaining = State.timeEvidence(value)
        if remaining and remaining > 0 then return remaining, key end
    end
    for _, key in ipairs({ "ResetAt", "NextAt", "NextAvailableAt" }) do
        local remaining = State.timeEvidence(caseValue(node, key))
        if remaining and remaining > 0 then return remaining, key end
    end
    return nil
end

State.obbyDifficultyNode = function(root, difficulty)
    if type(root) ~= "table" then return nil end
    local direct = caseValue(root, difficulty)
    if type(direct) == "table" then return direct, tostring(difficulty) end
    if direct ~= nil then return { Available = direct }, tostring(difficulty) end
    for _, bucketName in ipairs({ "Difficulties", "Difficulty", "Modes", "Obbies", "Courses" }) do
        local bucket = caseValue(root, bucketName)
        local value = type(bucket) == "table" and caseValue(bucket, difficulty) or nil
        if type(value) == "table" then return value, bucketName .. "." .. difficulty end
        if value ~= nil then return { Available = value }, bucketName .. "." .. difficulty end
    end
    return nil
end

State.obbyDifficultyEvidence = function(root, difficulty, ui)
    local history = type(root) == "table" and caseValue(root, "History") or nil
    if history == nil and type(root) == "table" then history = {} end
    if type(history) == "table" and type(Data.ObbyInfo) == "table"
        and type(Data.ObbyInfo.IsUnlocked) == "function" then
        local ok, unlocked = pcall(Data.ObbyInfo.IsUnlocked, difficulty, history)
        if ok and type(unlocked) == "boolean" then
            return unlocked, "Obbies.History:" .. tostring(difficulty)
        end
    end
    local node, path = State.obbyDifficultyNode(root, difficulty)
    if type(node) == "table" then
        local cd, cdKey = State.obbyCooldownRemaining(node)
        if cd then return false, tostring(path) .. "." .. tostring(cdKey) end
        for _, key in ipairs({ "Locked", "Disabled", "Unavailable" }) do
            if caseValue(node, key) == true then return false, tostring(path) .. "." .. key end
        end
        for _, key in ipairs({ "Unlocked", "Available", "CanStart", "CanPlay", "Enabled", "Ready" }) do
            if caseValue(node, key) == false then return false, tostring(path) .. "." .. key .. "=false" end
        end
        for _, key in ipairs({ "Unlocked", "Available", "CanStart", "CanPlay", "Enabled", "Ready" }) do
            if caseValue(node, key) == true then return true, tostring(path) .. "." .. key end
        end
    end
    local sawList = false
    for _, listName in ipairs({ "AvailableDifficulties", "UnlockedDifficulties",
        "DifficultiesAvailable", "DifficultiesUnlocked" }) do
        local list = type(root) == "table" and caseValue(root, listName) or nil
        if type(list) == "table" then
            sawList = true
            local direct = caseValue(list, difficulty)
            if direct == true or direct == 1 then return true, listName .. "." .. difficulty end
            if direct == false or direct == 0 then return false, listName .. "." .. difficulty .. "=false" end
            for _, value in pairs(list) do
                if tostring(value):lower() == tostring(difficulty):lower() then return true, listName .. ".list" end
            end
        end
    end
    if sawList then return false, "difficulty-not-listed" end
    if ui and ui.difficulties and ui.difficulties[difficulty] == true then
        return true, ui.difficultyReasons[difficulty] or ("ui." .. difficulty)
    end
    return nil, "difficulty-unknown"
end


State.obbyDifficultySchemaExposed = function(root, ui)
    if type(root) == "table" then
        if type(caseValue(root, "History")) == "table" and type(Data.ObbyInfo) == "table" then
            return true
        end
        for _, key in ipairs({ "Difficulties", "Difficulty", "Modes", "Obbies", "Courses",
            "AvailableDifficulties", "UnlockedDifficulties", "DifficultiesAvailable",
            "DifficultiesUnlocked" }) do
            if type(caseValue(root, key)) == "table" then return true end
        end
        for _, difficulty in ipairs(obbyDifficultyChoices()) do
            if caseValue(root, difficulty) ~= nil then return true end
        end
    end
    if ui then
        for _, difficulty in ipairs(obbyDifficultyChoices()) do
            if (ui.difficulties and ui.difficulties[difficulty] ~= nil)
                or (ui.difficultyButtons and ui.difficultyButtons[difficulty]) then return true end
        end
    end
    return false
end

State.selectObbyDifficulty = function(selected, snapshot)
    selected = tostring(selected or "Hard")
    local rec = snapshot and snapshot.difficulties and snapshot.difficulties[selected]
    if rec and rec.available == true then return selected, rec.reason, false end
    local selectedReason = rec and rec.reason or "difficulty-unknown"
    return nil, selectedReason, false, selectedReason
end

State.resolveObbyRemotes = function()
    if not State.obbyRemoteWatchArmed then
        State.obbyRemoteWatchArmed = true
        local function invalidate(remote)
            if remote and remote.Name == "StartObby" then
                State.obbyRemoteInfo, State.obbyRemoteResolved = nil, false
                if State.requestObbyWake then State.requestObbyWake("remote-change") end
            end
        end
        UI.trackConnection(Services.ReplicatedStorage.DescendantAdded:Connect(invalidate))
        UI.trackConnection(Services.ReplicatedStorage.DescendantRemoving:Connect(invalidate))
    end
    local info = State.obbyRemoteInfo
    if info and info.start and info.start.instance and info.start.instance.Parent then return info end
    if State.obbyRemoteResolved then return info or { start = nil } end
    info = { start = nil }
    local folder = Services.ReplicatedStorage:FindFirstChild("Events")
    local remote = folder and folder:FindFirstChild("StartObby")
    if Daily.isRemote(remote) then
        local okPath, path = pcall(function() return remote:GetFullName() end)
        info.start = { instance = remote, path = okPath and path or remote.Name,
            class = remote.ClassName, mode = remote:IsA("RemoteFunction") and "InvokeServer" or "FireServer" }
        Data.Events.StartObby = remote
    end
    State.obbyRemoteInfo = info
    State.obbyRemoteResolved = true
    if info.start then
        State.eventDiag("obby-remote", "[ObbyRemote] path=" .. info.start.path .. " class="
            .. info.start.class .. " mode=" .. info.start.mode, "DEBUG")
    end
    return info
end

State.callResolvedRemote = function(info, module, ...)
    if not (info and info.instance and info.instance.Parent) then return false, false, "remote-missing" end
    local args = table.pack(...)
    State.perfRemote(module)
    local ok, result = pcall(function()
        if info.mode == "InvokeServer" then return info.instance:InvokeServer(unpackArgs(args, 1, args.n)) end
        info.instance:FireServer(unpackArgs(args, 1, args.n))
        return true
    end)
    return true, ok and result ~= false, ok and result or tostring(result)
end

State.obbyCooldownTransition = function(input)
    input = input or {}
    if input.enabled == false then return { state = "DISABLED", shouldStart = false } end
    if input.generationValid == false then return { state = "UNKNOWN", shouldStart = false } end
    local lastStart = tonumber(input.lastStart)
    local cooldown = tonumber(input.cooldown)
    local now = tonumber(input.now)
    if lastStart == nil or cooldown == nil or cooldown < 0 or now == nil then
        return { state = "UNKNOWN", shouldStart = false }
    end
    local readyAt = lastStart > 0 and (lastStart + cooldown) or 0
    local remaining = lastStart > 0 and math.max(0, readyAt - now) or 0
    if input.pending then
        return {
            state = "START_PENDING",
            readyAt = readyAt,
            remaining = remaining,
            shouldStart = false,
            retryAllowed = (tonumber(input.retryCount) or 0) < 1,
        }
    end
    if remaining > 0 then
        return {
            state = "COOLDOWN",
            readyAt = readyAt,
            remaining = remaining,
            wakeIn = remaining,
            shouldStart = false,
        }
    end
    if input.difficultyAvailable ~= true then
        return {
            state = "READY_BLOCKED",
            readyAt = readyAt,
            remaining = 0,
            shouldStart = false,
        }
    end
    if tonumber(input.attemptedReadyAt) == readyAt then
        return {
            state = "WAITING_STATE_CHANGE",
            readyAt = readyAt,
            remaining = 0,
            shouldStart = false,
        }
    end
    return {
        state = "READY",
        readyAt = readyAt,
        remaining = 0,
        shouldStart = true,
    }
end

State.runObbyPureTests = function()
    local failures, total = {}, 0
    local function check(name, input, predicate)
        total = total + 1
        local ok, result = pcall(State.obbyCooldownTransition, input)
        if not ok or not predicate(result) then
            failures[#failures + 1] = name .. ":" .. tostring(ok and result.state or result)
        end
    end
    check("cooldown-10", { lastStart = 100, cooldown = 20, now = 110,
        difficultyAvailable = true }, function(r) return r.state == "COOLDOWN" and r.wakeIn == 10 end)
    check("wake-zero", { lastStart = 100, cooldown = 20, now = 120,
        difficultyAvailable = true }, function(r) return r.state == "READY" and r.shouldStart end)
    check("toggle-off", { enabled = false }, function(r) return r.state == "DISABLED" end)
    check("reload-same-cooldown", { lastStart = 100, cooldown = 20, now = 115,
        difficultyAvailable = true }, function(r) return r.readyAt == 120 and r.remaining == 5 end)
    check("last-start-changed", { lastStart = 200, cooldown = 20, now = 205,
        difficultyAvailable = true }, function(r) return r.readyAt == 220 end)
    check("cooldown-changed", { lastStart = 100, cooldown = 30, now = 110,
        difficultyAvailable = true }, function(r) return r.readyAt == 130 and r.remaining == 20 end)
    check("duplicate-wake", { lastStart = 100, cooldown = 20, now = 110,
        difficultyAvailable = true }, function(r) return r.readyAt == 120 and r.wakeIn == 10 end)
    check("clock-behind", { lastStart = 100, cooldown = 20, now = 95,
        difficultyAvailable = true }, function(r) return r.remaining == 25 end)
    check("server-still-cooldown", { lastStart = 101, cooldown = 20, now = 120,
        difficultyAvailable = true }, function(r) return r.state == "COOLDOWN" and r.remaining == 1 end)
    check("ready-real", { lastStart = 100, cooldown = 20, now = 121,
        difficultyAvailable = true }, function(r) return r.shouldStart == true end)
    check("one-start", { lastStart = 100, cooldown = 20, now = 121,
        difficultyAvailable = true, attemptedReadyAt = 120 },
        function(r) return r.state == "WAITING_STATE_CHANGE" and not r.shouldStart end)
    check("single-retry", { lastStart = 100, cooldown = 20, now = 121,
        difficultyAvailable = true, pending = true, retryCount = 0 },
        function(r) return r.state == "START_PENDING" and r.retryAllowed == true end)
    check("persistent-model", { lastStart = 100, cooldown = 20, now = 110,
        difficultyAvailable = true, activeModel = true },
        function(r) return r.state == "COOLDOWN" end)
    check("old-model", { lastStart = 100, cooldown = 20, now = 121,
        difficultyAvailable = true, activeModel = "old" },
        function(r) return r.state == "READY" end)
    check("difficulty-changed", { lastStart = 100, cooldown = 20, now = 121,
        difficultyAvailable = false }, function(r) return r.state == "READY_BLOCKED" end)
    check("generation-invalid", { lastStart = 100, cooldown = 20, now = 121,
        difficultyAvailable = true, generationValid = false },
        function(r) return r.state == "UNKNOWN" end)
    return { total = total, passed = total - #failures, failures = failures }
end
State.obbyPureTestResults = State.runObbyPureTests()

-- Read-only cooldown probe for the preview label when the Auto Obby controller
-- is switched off and therefore never populates State.obbyReadyAt. Same source
-- (Obbies.LastSummonedStart + ObbyInfo.SummonCooldown), same clock domain, no
-- Remote, no snapshot build, throttled so the 1 s label never walks the data.
State.obbyReadFallbackReadyAt = function()
    local cached = State.obbyFallbackReadyAt
    if cached ~= nil and (os.clock() - (State.obbyFallbackReadAt or 0)) < 5 then
        return cached
    end
    State.obbyFallbackReadAt = os.clock()
    State.obbyFallbackReadyAt = nil
    local ok, readyAt = pcall(function()
        local node = State.obbyFindNode(gameData())
        if type(node) ~= "table" then return nil end
        local lastStart = tonumber(caseValue(node, "LastSummonedStart"))
        local cooldown = type(Data.ObbyInfo) == "table"
            and tonumber(Data.ObbyInfo.SummonCooldown) or nil
        if not lastStart or not cooldown or cooldown <= 0 then return nil end
        return lastStart + cooldown
    end)
    if ok then State.obbyFallbackReadyAt = readyAt end
    return State.obbyFallbackReadyAt
end

State.buildObbySnapshot = function(data)
    data = data or gameData()
    local node, path = State.obbyFindNode(data)
    local nativeLastStartValue = type(node) == "table"
        and caseValue(node, "LastSummonedStart") or nil
    if path == "Obbies" and type(node) == "table" and nativeLastStartValue == nil then
        nativeLastStartValue = 0
    end
    local nativeCooldownValue = type(Data.ObbyInfo) == "table"
        and Data.ObbyInfo.SummonCooldown or nil
    local nativeLastStart = tonumber(nativeLastStartValue)
    local nativeCooldown = tonumber(nativeCooldownValue)
    local nativeSchema = nativeLastStartValue ~= nil and nativeLastStart ~= nil
        and nativeCooldownValue ~= nil and nativeCooldown ~= nil and nativeCooldown > 0
    local ui = (Settings.handleObstacleCourse and not nativeSchema
            and State.refreshObbyUiSnapshot(false))
        or { state = "UNKNOWN", difficulties = {}, signature = "none", epoch = 0 }
    local snapshot = { data = data, node = node, path = path, ui = ui, phase = "UNKNOWN",
        reason = "no-positive-proof", cooldown = nil, running = false, ready = false,
        difficulties = {}, selected = Settings.obstacleDifficulty or "Hard", proofSource = nil }
    for _, difficulty in ipairs(obbyDifficultyChoices()) do
        local available, reason = State.obbyDifficultyEvidence(node, difficulty, ui)
        snapshot.difficulties[difficulty] = { available = available, reason = reason }
    end
    -- Exact native Merge Shop lifecycle, proved from ObbyPopup/ObbyController:
    -- READY is the 10,800s LastSummonedStart edge; RUNNING is the locally cloned
    -- Workspace.ActiveObby model; StartObby takes one difficulty string.
    if nativeSchema then
        local lastStart = nativeLastStart
        local cooldown = nativeCooldown
        local activeFolder = Services.Workspace:FindFirstChild("ActiveObby")
        local activeModel = activeFolder and activeFolder:FindFirstChildWhichIsA("Model")
        snapshot.nativeLastSummoned = caseValue(node, "LastSummoned")
        snapshot.nativeLastSummonedStart = lastStart
        snapshot.nativeCooldown = cooldown
        snapshot.nativeActiveModel = activeModel
        -- Decompiled ObbyPopup/ObbyController use os.time() against the
        -- replicated Unix LastSummonedStart. Keep the same clock domain.
        local nowUnix = os.time()
        local transition = State.obbyCooldownTransition({
            lastStart = lastStart,
            cooldown = cooldown,
            now = nowUnix,
            difficultyAvailable = true,
        })
        snapshot.readyAt = transition.readyAt
        snapshot.nowUnix = nowUnix
        snapshot.remaining = transition.remaining or 0
        -- ActiveObby is a persistent world course and may remain after this
        -- player's reward.  It proves RUNNING only while our own start/completion
        -- transaction is active; otherwise LastSummonedStart owns the phase.
        -- STARTING is deliberately excluded: a persistent old model must not
        -- turn the pre-dispatch revalidation into a false RUNNING state.
        -- New-model/acceptance proofs are handled explicitly by processObby.
        local localRunActive = State.obbyState == "running" or State.obbyBusy
        if activeModel and localRunActive and transition.state ~= "READY" then
            snapshot.phase = "RUNNING"
            snapshot.reason = "Workspace.ActiveObby." .. tostring(activeModel.Name)
            snapshot.running = true
            snapshot.proofSource = "native-world"
        else
            local remaining = transition.remaining or 0
            if transition.state == "COOLDOWN" then
                snapshot.phase, snapshot.reason, snapshot.cooldown =
                    "COOLDOWN", "Obbies.LastSummonedStart", remaining
                snapshot.proofSource = "native-data"
            else
                snapshot.phase, snapshot.reason, snapshot.ready =
                    "READY", "Obbies.LastSummonedStart-ready", true
                snapshot.proofSource = "native-data"
            end
        end
    end
    if type(node) == "table" then
        for _, key in ipairs({ "Locked", "Disabled", "Unavailable" }) do
            if caseValue(node, key) == true then snapshot.phase, snapshot.reason = "COOLDOWN", path .. "." .. key; break end
        end
        if snapshot.phase == "UNKNOWN" and caseValue(node, "Unlocked") == false then
            snapshot.phase, snapshot.reason = "COOLDOWN", path .. ".Unlocked=false"
        end
        local cd, cdKey = State.obbyCooldownRemaining(node)
        if cd then snapshot.phase, snapshot.reason, snapshot.cooldown = "COOLDOWN", path .. "." .. cdKey, cd end
        if snapshot.phase == "UNKNOWN" then
            for _, key in ipairs({ "Running", "Active", "InProgress", "Started" }) do
                if caseValue(node, key) == true then
                    snapshot.phase, snapshot.reason, snapshot.running = "RUNNING", path .. "." .. key, true
                    break
                end
            end
        end
        if snapshot.phase == "UNKNOWN" then
            for _, key in ipairs({ "CanStart", "CanPlay", "Available", "Ready", "CanEnter" }) do
                if caseValue(node, key) == false then snapshot.phase, snapshot.reason = "COOLDOWN", path .. "." .. key .. "=false"; break end
            end
        end
        if snapshot.phase == "UNKNOWN" then
            for _, key in ipairs({ "CanStart", "Ready", "Available", "CanPlay", "CanEnter" }) do
                if caseValue(node, key) == true then
                    snapshot.phase, snapshot.reason, snapshot.ready, snapshot.proofSource = "READY", path .. "." .. key, true, "data"
                    break
                end
            end
        end
    end
    if snapshot.phase == "UNKNOWN" and ui.state == "COOLDOWN" then snapshot.phase, snapshot.reason = "COOLDOWN", ui.reason end
    if snapshot.phase == "UNKNOWN" and ui.state == "READY" then
        snapshot.phase, snapshot.reason, snapshot.ready, snapshot.proofSource = "READY", ui.reason, true, "ui"
    end
    snapshot.difficulty, snapshot.difficultyReason, snapshot.fallback, snapshot.selectedReason =
        State.selectObbyDifficulty(snapshot.selected, snapshot)
    snapshot.difficultySchemaExposed = State.obbyDifficultySchemaExposed(node, ui)
    snapshot.difficultyProofSource = tostring(snapshot.difficultyReason or ""):find("^ui%.") and "ui" or "data"
    snapshot.remotes = State.resolveObbyRemotes()
    local resetPhase, resetGeneration = "none", nil
    if snapshot.nativeLastSummonedStart ~= nil then
        resetPhase = snapshot.phase == "READY" and "ready" or "cooldown"
        resetGeneration = snapshot.nativeLastSummonedStart
    end
    if type(node) == "table" then
        for _, key in ipairs({ "ResetAt", "NextAt", "NextAvailableAt" }) do
            local remaining, kind, generation = State.timeEvidence(caseValue(node, key))
            if remaining ~= nil then
                resetPhase = remaining > 0 and "cooldown" or "ready"
                if kind == "epoch" then resetGeneration = generation end
                break
            end
        end
    end
    snapshot.resetGeneration = resetGeneration
    if type(node) == "table" then
        local generationParts = {}
        for _, key in ipairs({ "ResetGeneration", "Generation", "Cycle", "RoundId", "ObbyId",
            "LastSummonedStart", "LastSummoned" }) do
            local value = caseValue(node, key)
            if value ~= nil then generationParts[#generationParts + 1] = key .. "=" .. tostring(value) end
        end
        snapshot.availabilityGeneration = #generationParts > 0 and table.concat(generationParts, ",") or nil
    end
    local cycleParts = {}
    if snapshot.availabilityGeneration then
        cycleParts[#cycleParts + 1] = "availability=" .. tostring(snapshot.availabilityGeneration)
    end
    if snapshot.resetGeneration ~= nil then
        cycleParts[#cycleParts + 1] = "reset=" .. tostring(snapshot.resetGeneration)
    end
    snapshot.cycleGeneration = #cycleParts > 0 and table.concat(cycleParts, "|") or nil
    local difficultySignature = {}
    for _, difficulty in ipairs(obbyDifficultyChoices()) do
        local rec = snapshot.difficulties[difficulty]
        difficultySignature[#difficultySignature + 1] = difficulty .. "=" .. tostring(rec and rec.available)
    end
    snapshot.readySignature = table.concat({ tostring(path), snapshot.phase, tostring(snapshot.running),
        table.concat(difficultySignature, ","), resetPhase, tostring(resetGeneration or "none"),
        tostring(snapshot.availabilityGeneration or "none"),
        tostring(ui.signature or "none"), tostring(ui.epoch or 0) }, "|")
    snapshot.signature = snapshot.readySignature .. "|selected=" .. tostring(snapshot.selected)
        .. "|using=" .. tostring(snapshot.difficulty)
    return snapshot
end

State.obbyAvailability = function(snapshot)
    snapshot = snapshot or State.buildObbySnapshot(gameData())
    if snapshot.phase == "READY" then return true, snapshot.reason, snapshot.signature end
    if snapshot.phase == "COOLDOWN" or snapshot.phase == "RUNNING" then
        return false, snapshot.reason, snapshot.signature
    end
    return nil, snapshot.reason, snapshot.signature
end

State.obbyStartDiag = function(snapshot, action, reason)
    local selected = snapshot and snapshot.selected
    local rec = snapshot and snapshot.difficulties and snapshot.difficulties[selected]
    local available
    if snapshot then
        if snapshot.phase == "READY" then
            available = true
        elseif snapshot.phase == "COOLDOWN" or snapshot.phase == "RUNNING" then
            available = false
        end
    end
    local sig = tostring(snapshot and snapshot.signature or "none"):sub(1, 96)
    local text = string.format("[ObbyStart] available=%s diff=%s action=%s selected=%s reason=%s sig=%s",
        tostring(available), tostring(rec and rec.available), tostring(action), tostring(selected),
        tostring(reason or (snapshot and snapshot.reason)), sig)
    if text == State.obbyDiagLast or (State.obbyDiagCount or 0) >= 16 then return end
    State.obbyDiagLast, State.obbyDiagCount = text, (State.obbyDiagCount or 0) + 1
    UI.log(text, "Obby", action == "blocked" and "WARN" or "DEBUG")
end


State.resolveObbyEndpoint = function(snapshot)
    local model = snapshot and snapshot.nativeActiveModel
    if typeof(model) ~= "Instance" or not model:IsDescendantOf(Services.Workspace) then
        model = nil
    end
    if not model and type(snapshot.node) == "table" then
        for _, key in ipairs({ "Model", "CourseModel", "ObbyModel", "Instance" }) do
            local value = caseValue(snapshot.node, key)
            if typeof(value) == "Instance" and value:IsDescendantOf(Services.Workspace) then model = value; break end
        end
    end
    local obbyId = type(snapshot.node) == "table" and (caseValue(snapshot.node, "ObbyId")
        or caseValue(snapshot.node, "Id") or caseValue(snapshot.node, "Name")) or nil
    if not model then
        for _, folderName in ipairs({ "ActiveObby", "Obbies", "Obby", "ObstacleCourses", "Courses" }) do
            local folder = Services.Workspace:FindFirstChild(folderName)
            if folder then
                model = (obbyId and folder:FindFirstChild(tostring(obbyId)))
                    or (snapshot.difficulty and folder:FindFirstChild(tostring(snapshot.difficulty)))
                    or (folderName == "ActiveObby" and folder:FindFirstChildWhichIsA("Model"))
                    or (folder:IsA("Model") and folder or nil)
                if model then break end
            end
        end
    end
    if not model then return nil, "model-unresolved", nil end
    local cacheKey = tostring(obbyId or snapshot.path) .. "|" .. tostring(snapshot.difficulty) .. "|" .. tostring(model)
    local cached = State.obbyEndpointCache
    if cached and cached.key == cacheKey and cached.model == model and model.Parent
        and cached.part and cached.part.Parent then return cached.part, cached.path, model end
    local best, bestScore, stack, visited = nil, nil, { model }, 0
    while #stack > 0 and visited < 800 do
        local obj = table.remove(stack)
        visited = visited + 1
        local low = tostring(obj.Name):lower()
        local score = 0
        if low == "obbyend" or low == "endobby" then score = 100 end
        if low:find("finish", 1, true) or low:find("endpoint", 1, true) then score = math.max(score, 80) end
        if low == "reward" or low == "prize" then score = math.max(score, 35) end
        local endpoint = obj:IsA("BasePart") and obj
            or (obj:IsA("Attachment") and obj)
            or (obj:IsA("Model") and (obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")))
        if endpoint and score > 0 and (not bestScore or score > bestScore) then
            best, bestScore = endpoint, score
        end
        local kids = obj:GetChildren()
        for i = #kids, 1, -1 do stack[#stack + 1] = kids[i] end
    end
    State.perfScan("obbyEndpoint", visited)
    if best then
        local okPath, path = pcall(function() return best:GetFullName() end)
        State.obbyEndpointCache = { key = cacheKey, model = model, part = best,
            path = okPath and path or best.Name }
        return best, State.obbyEndpointCache.path, model
    end
    return nil, "endpoint-unresolved", model
end

State.clearObbyUiWatch = function()
    for _, conn in ipairs(State.obbyUiConnections or {}) do
        UI.removeTrackedConnection(conn)
        pcall(function() conn:Disconnect() end)
    end
    State.obbyUiConnections = nil
    State.obbyUiWatchRoot = nil
end

State.cancelObbyClockWake = function()
    State.obbyClockToken = (State.obbyClockToken or 0) + 1
    State.obbyClockDue = nil
    State.obbyClockReadyAt = nil
    if State.obbyClockTask then
        pcall(task.cancel, State.obbyClockTask)
        State.obbyClockTask = nil
    end
end

State.scheduleObbyClockWake = function(seconds, source, readyAt)
    seconds = tonumber(seconds)
    if not (seconds and seconds > 0 and Settings.handleObstacleCourse and not State.closed) then return end
    local now = tick()
    local due = now + seconds
    readyAt = tonumber(readyAt)
    if State.obbyClockTask and readyAt ~= nil
        and State.obbyClockReadyAt == readyAt and State.obbyClockDue
        and State.obbyClockDue > now and coroutine.status(State.obbyClockTask) ~= "dead" then return end
    if State.obbyClockTask then
        pcall(task.cancel, State.obbyClockTask)
        State.obbyClockTask = nil
    end
    State.obbyClockToken = (State.obbyClockToken or 0) + 1
    local token = State.obbyClockToken
    State.obbyClockDue = due
    State.obbyClockReadyAt = readyAt
    State.obbyClockTask = task.delay(seconds + 0.015, function()
        if token ~= State.obbyClockToken or State.closed
            or not Settings.handleObstacleCourse then return end
        State.obbyClockTask = nil
        State.obbyClockDue = nil
        State.obbyClockReadyAt = nil
        State.requestObbyWake("clock:" .. tostring(source or "state"), false)
    end)
end

State.armObbyPendingTimeout = function(pending)
    if not pending then return end
    pending.timeoutToken = (pending.timeoutToken or 0) + 1
    local token = pending.timeoutToken
    State.cancelTaskField("obbyPendingTask")
    State.obbyPendingTask = task.delay(2.0, function()
        State.obbyPendingTask = nil
        if State.closed or not State.running or not Settings.handleObstacleCourse
            or State.obbyPendingStart ~= pending or pending.timeoutToken ~= token
            or (State.obbyToggleGeneration or 0) ~= (pending.toggleGeneration or 0) then
            return
        end
        State.requestObbyWake("start-confirmation-timeout", false)
    end)
end

State.armObbyWorldConfirmationTimeout = function(pending)
    if not pending then return end
    pending.timeoutToken = (pending.timeoutToken or 0) + 1
    local token = pending.timeoutToken
    State.cancelTaskField("obbyPendingTask")
    State.obbyPendingTask = task.delay(5.0, function()
        State.obbyPendingTask = nil
        if State.closed or not State.running or not Settings.handleObstacleCourse
            or State.obbyPendingStart ~= pending or pending.timeoutToken ~= token
            or not pending.acceptedAt
            or (State.obbyToggleGeneration or 0) ~= (pending.toggleGeneration or 0) then
            return
        end
        State.requestObbyWake("accepted-world-timeout", false)
    end)
end

State.requestObbyWake = function(reason, invalidateUi)
    if State.closed or not State.running or not Settings.handleObstacleCourse then return false end
    if tostring(reason):find("replica", 1, true)
        or tostring(reason):find("datareplica", 1, true) then
        State.obbyNodeCache = nil
    end
    if invalidateUi and State.invalidateFeatureUiCache then
        State.invalidateFeatureUiCache("obby")
        State.obbyUiWatchDirty = true
    end
    if State.obbyWakeQueued then
        State.obbyWakeAgain = true
        return true
    end
    State.obbyWakeQueued = true
    task.defer(function()
        if not State.closed and State.running and Settings.handleObstacleCourse and processObby then
            State.perfCall("obby", processObby)
        end
        local rebuildWatch = State.obbyUiWatchDirty == true
        State.obbyUiWatchDirty = false
        State.obbyWakeQueued = false
        if not State.closed and Settings.handleObstacleCourse and State.ensureObbyUiWatch then
            State.ensureObbyUiWatch(rebuildWatch)
        end
        if State.obbyWakeAgain then
            State.obbyWakeAgain = false
            State.requestObbyWake("coalesced")
        end
    end)
    return true
end

State.ensureObbyUiWatch = function(force)
    if State.closed or not Settings.handleObstacleCourse or not PlayerGui then
        State.clearObbyUiWatch()
        return
    end
    local nativeNode = State.obbyFindNode(gameData())
    local nativeLastStart = type(nativeNode) == "table"
        and tonumber(caseValue(nativeNode, "LastSummonedStart")) or nil
    local nativeCooldown = type(Data.ObbyInfo) == "table"
        and tonumber(Data.ObbyInfo.SummonCooldown) or nil
    if nativeLastStart ~= nil and nativeCooldown ~= nil and nativeCooldown > 0 then
        State.clearObbyUiWatch()
        return
    end
    local cache = getFeatureUiCache and getFeatureUiCache("obby", force == true) or nil
    local root = cache and cache.root or nil
    if not force and root and State.obbyUiWatchRoot == root and State.obbyUiConnections then return end
    State.clearObbyUiWatch()
    State.obbyUiWatchRoot = root
    State.obbyUiConnections = {}
    local function watch(signal, callback)
        local conn = UI.trackConnection(signal:Connect(callback))
        State.obbyUiConnections[#State.obbyUiConnections + 1] = conn
    end
    local function changed(rebuild)
        if rebuild then State.obbyUiEpoch = (State.obbyUiEpoch or 0) + 1 end
        State.requestObbyWake("ui-change", rebuild)
    end
    if root and root.Parent then
        local rootName = tostring(root.Name):lower()
        local nativeRoot = rootName:find("obby", 1, true)
            or rootName:find("obstacle", 1, true)
        if root:IsA("ScreenGui") then
            watch(root:GetPropertyChangedSignal("Enabled"), changed)
        elseif root:IsA("GuiObject") then
            watch(root:GetPropertyChangedSignal("Visible"), changed)
        end
        local ancestor, depth = root.Parent, 0
        while ancestor and ancestor ~= PlayerGui and depth < 8 do
            depth = depth + 1
            if ancestor:IsA("ScreenGui") then
                watch(ancestor:GetPropertyChangedSignal("Enabled"), changed)
                break
            elseif ancestor:IsA("GuiObject") and (not nativeRoot or ancestor.Name == "Rewards") then
                watch(ancestor:GetPropertyChangedSignal("Visible"), changed)
            end
            ancestor = ancestor.Parent
        end
        if not nativeRoot then
            watch(root.DescendantAdded, function(obj)
                if obj:IsA("GuiButton") or obj:IsA("TextLabel") then changed(true) end
            end)
            watch(root.DescendantRemoving, function(obj)
                if obj:IsA("GuiButton") or obj:IsA("TextLabel") then changed(true) end
            end)
        end
        watch(root.AncestryChanged, function(_, parent) if not parent then changed(true) end end)
        for _, button in ipairs(cache.buttons or {}) do
            if button and button.Parent then
                if button:IsA("TextButton") then watch(button:GetPropertyChangedSignal("Text"), changed) end
                watch(button:GetPropertyChangedSignal("Visible"), changed)
                watch(button:GetPropertyChangedSignal("Active"), changed)
                watch(button.AncestryChanged, function(_, parent) if not parent then changed(true) end end)
            end
        end
        local labelCount = 0
        for _, label in ipairs(cache.labels or {}) do
            if labelCount >= 64 then break end
            if label and label.Parent and label:IsA("TextLabel") then
                labelCount = labelCount + 1
                watch(label:GetPropertyChangedSignal("Text"), changed)
                watch(label:GetPropertyChangedSignal("Visible"), changed)
            end
        end
    else
        watch(PlayerGui.DescendantAdded, function(obj)
            if not (obj:IsA("GuiButton") or obj:IsA("TextLabel")) then return end
            local evidence = tostring(obj.Name or ""):lower()
            if obj:IsA("TextButton") or obj:IsA("TextLabel") then
                evidence = evidence .. " " .. tostring(obj.Text or ""):lower()
            end
            if State.obbyKeyLike(evidence) then changed(true) end
        end)
    end
end

State.ensureObbyWorldWatch = function()
    if State.obbyWorldWatchArmed then return end
    State.obbyWorldWatchArmed = true
    State.obbyWorldFolders = State.obbyWorldFolders or setmetatable({}, { __mode = "k" })
    local function changed(obj)
        if not Settings.handleObstacleCourse or not obj then return end
        if State.obbyKeyLike(obj.Name) then
            State.obbyWorldEpoch = (State.obbyWorldEpoch or 0) + 1
            State.obbyEndpointCache = nil
            State.requestObbyWake("model-change")
        end
    end
    local function bind(folder)
        if not folder or State.obbyWorldFolders[folder] then return end
        State.obbyWorldFolders[folder] = true
        UI.trackConnection(folder.ChildAdded:Connect(function(obj)
            State.obbyWorldEpoch = (State.obbyWorldEpoch or 0) + 1
            State.obbyWorldAddedEpoch = (State.obbyWorldAddedEpoch or 0) + 1
            State.obbyEndpointCache = nil
            State.requestObbyWake("model-added")
        end))
        UI.trackConnection(folder.ChildRemoved:Connect(function(obj)
            State.obbyWorldEpoch = (State.obbyWorldEpoch or 0) + 1
            State.obbyEndpointCache = nil
            State.requestObbyWake("model-removed")
        end))
    end
    for _, name in ipairs({ "ActiveObby", "Obbies", "Obby", "ObstacleCourses", "Courses" }) do
        bind(Services.Workspace:FindFirstChild(name))
    end
    UI.trackConnection(Services.Workspace.ChildAdded:Connect(function(obj)
        if State.obbyKeyLike(obj.Name) then
            State.obbyWorldAddedEpoch = (State.obbyWorldAddedEpoch or 0) + 1
        end
        changed(obj)
        if State.obbyKeyLike(obj.Name) then bind(obj) end
    end))
    UI.trackConnection(Services.Workspace.ChildRemoved:Connect(changed))
end

State.clearObbyEndpointWatch = function()
    local conn = State.obbyEndpointConnection
    State.obbyEndpointConnection = nil
    if conn then
        UI.removeTrackedConnection(conn)
        pcall(function() conn:Disconnect() end)
    end
end

State.restoreObbyCharacter = function()
    State.cancelTaskField("obbyPendingTask")
    State.cancelTaskField("obbyFinishTask")
    local record = State.obbyCompletion or State.obbyPendingStart
    State.obbyCompletion = nil
    State.obbyPendingStart = nil
    if record and record.characterMoved and record.root and record.root.Parent
        and player.Character == record.character then
        pcall(function()
            record.root.CFrame = record.original
            record.root.AssemblyLinearVelocity = Vector3.zero
        end)
    end
    if State.characterCFrameOwner == "obby" then State.characterCFrameOwner = nil end
end

State.cancelObbyCompletion = function(reason)
    local pending = State.obbyPendingStart
    local preDispatch = State.obbyState == "starting" and pending
        and not pending.dispatchStarted and not pending.dispatched
    local wasActive = State.obbyBusy or State.obbyState == "starting"
        or State.obbyState == "running" or State.obbyState == "completed"
    State.obbyCompletionToken = (State.obbyCompletionToken or 0) + 1
    State.obbyFinishingToken = nil
    State.obbyWakeAfterCFrame = nil
    State.clearObbyEndpointWatch()
    State.restoreObbyCharacter()
    State.obbyBusy = false
    -- Auto Obby never moves the character (characterMoved stays false), so the
    -- restore above is only a safety net.
    State.obbyState = preDispatch and "idle" or (wasActive and "waitingReset" or "idle")
end

State.finishObbyCompletion = function(token, _, reason)
    if token ~= State.obbyCompletionToken or not State.obbyBusy then return end
    -- Bookkeeping only: Auto Obby never teleports the character to the finish
    -- (the old version jumped to the top of the course and back).
    State.obbyFinishingToken = nil
    State.clearObbyEndpointWatch()
    State.restoreObbyCharacter()
    State.obbyBusy = false
    State.obbyState = "waitingReset"
    State.obbyLastCompletion = tostring(reason or "released")
    State.requestObbyWake("completion")
    if Settings.collectDrops and State.requestPickupWake then State.requestPickupWake("obby-release") end
end

State.obbyModelMatchesPending = function(model, snapshot, pending)
    if not (model and model.Parent and pending) then return false end
    if pending.beforeLastSummonedStart ~= nil and snapshot
        and snapshot.nativeLastSummonedStart == pending.beforeLastSummonedStart then
        return false
    end
    local function norm(value)
        return tostring(value or ""):lower():gsub("[^%w]", "")
    end
    local wanted = norm(pending.difficulty)
    if wanted == "" then return false end
    local summoned = norm(snapshot and snapshot.nativeLastSummoned)
    if summoned ~= "" and summoned ~= wanted then return false end
    local modelName = norm(model.Name)
    local modelDifficulty
    for _, difficulty in ipairs(obbyDifficultyChoices()) do
        local key = norm(difficulty)
        if modelName == key or modelName:find(key, 1, true) then
            modelDifficulty = key
            break
        end
    end
    if modelDifficulty and modelDifficulty ~= wanted then return false end
    return summoned == wanted or modelDifficulty == wanted
end

State.enterObbyRunning = function(pending, snapshot, proof)
    if not pending or State.obbyPendingStart ~= pending or State.obbyState ~= "starting" then return false end
    -- The course is running on the server. Auto Obby never moves the
    -- character: the player stays where they are, the course energy is
    -- claimed by Auto Pickup from where the player stands, and the run is left
    -- to the server's time limit. The next start waits for the next READY.
    State.cancelTaskField("obbyPendingTask")
    State.obbyPendingStart = nil
    State.obbyBusy = false
    State.obbyState = "waitingReset"
    if snapshot and snapshot.phase == "RUNNING" then
        State.obbyLastAvailability = false
        State.obbyResetObserved = true
    end
    State.obbyFailedSignature = nil
    State.obbyFiredSignature = tostring(pending.generation) .. "|" .. tostring(pending.signature)
    if not pending.acceptanceCounted then UI.bumpActionCounter("obby", 1) end
    State.obbyStartDiag(snapshot, "running", tostring(proof) .. ":stay-in-place")
    if Settings.collectDrops and State.requestPickupWake then State.requestPickupWake("obby-started") end
    return true
end

function processObby()
    if State.closed or not State.running or not Settings.handleObstacleCourse then return false end
    if State.characterCFrameOwner and State.characterCFrameOwner ~= "obby" then
        State.obbyWakeAfterCFrame = true
        return false
    end
    State.obbyWakeAfterCFrame = nil

    local snapshot = State.buildObbySnapshot(gameData())
    State.lastObbySnapshot = snapshot
    State.obbyLastStart = snapshot.nativeLastSummonedStart
    State.obbyCooldown = snapshot.nativeCooldown
    State.obbyReadyAt = snapshot.readyAt
    State.obbyRemaining = snapshot.remaining or snapshot.cooldown
    local available, reason, signature = State.obbyAvailability(snapshot)
    local clockRemaining = snapshot.nativeLastSummonedStart ~= nil and snapshot.remaining or snapshot.cooldown
    if (snapshot.phase == "COOLDOWN" or snapshot.phase == "RUNNING") and clockRemaining
        and clockRemaining > 0 and clockRemaining < math.huge then
        State.scheduleObbyClockWake(clockRemaining, snapshot.reason, snapshot.readyAt)
    elseif snapshot.phase == "READY" or snapshot.phase == "RUNNING" then
        if State.obbyClockDue then State.cancelObbyClockWake() end
    elseif State.obbyClockDue then
        State.cancelObbyClockWake()
    end
    signature = tostring(signature or "none")
    local previousAvailability = State.obbyLastAvailability
    local cycle = snapshot.cycleGeneration
    local cycleChanged = available == true and cycle ~= nil and State.obbyLastReadyCycle ~= nil
        and tostring(cycle) ~= tostring(State.obbyLastReadyCycle)
    local explicitUnavailable = available == false and snapshot.phase ~= "RUNNING"

    if explicitUnavailable then
        State.obbyLastAvailability = false
        if State.obbyState == "starting" or State.obbyState == "running"
            or State.obbyState == "completed" or State.obbyState == "waitingReset" then
            State.obbyResetObserved = true
        elseif State.obbyState ~= "idle" then
            State.obbyState = "locked"
        end
    end
    if snapshot.phase == "RUNNING" and (State.obbyPendingStart
        or State.obbyBusy or State.obbyFiredSignature) then
        State.obbyLastAvailability = false
        State.obbyResetObserved = true
    end

    -- STARTING is a real pending state.  FireServer success, LastSummonedStart,
    -- and the server start signal only prove acceptance.  Replicated RUNNING or
    -- a newly-added Obby world model is required before the run counts as
    -- started. The character itself is never moved.
    if State.obbyState == "starting" and State.obbyPendingStart then
        local pending = State.obbyPendingStart
        local transactionStarted = pending.dispatchStarted == true or pending.dispatched == true
        local acceptedProof
        if transactionStarted and pending.beforeLastSummonedStart ~= nil
            and snapshot.nativeLastSummonedStart ~= nil
            and snapshot.nativeLastSummonedStart ~= pending.beforeLastSummonedStart
            and snapshot.nativeLastSummoned == pending.difficulty then
            acceptedProof = "replica:Obbies.LastSummonedStart-changed"
        elseif transactionStarted
            and (State.obbyRunningSignalEpoch or 0) > (pending.runningSignalEpoch or 0)
            and (snapshot.nativeLastSummoned == nil or snapshot.nativeLastSummoned == pending.difficulty) then
            acceptedProof = "server-start-signal"
        end
        local runningProof
        if transactionStarted and snapshot.phase == "RUNNING"
            and snapshot.difficulty == pending.difficulty
            and (snapshot.nativeLastSummoned == nil or snapshot.nativeLastSummoned == pending.difficulty) then
            runningProof = "replica:" .. tostring(snapshot.reason)
        elseif transactionStarted
            and (State.obbyWorldAddedEpoch or 0) > (pending.worldAddedEpoch or 0) then
            local endpoint, _, model = State.resolveObbyEndpoint(snapshot)
            local worldChanged = (model and model ~= pending.worldModel)
                or (endpoint and endpoint ~= pending.worldEndpoint)
            if worldChanged and acceptedProof
                and State.obbyModelMatchesPending(model, snapshot, pending) then
                runningProof = "world-course-added"
            end
        end
        if runningProof then return State.enterObbyRunning(pending, snapshot, runningProof) end

        if acceptedProof then
            -- LastSummonedStart changing is already authoritative acceptance.
            -- A new world model remains optional completion evidence; a
            -- persistent old ActiveObby is never reused as that evidence.
            if not pending.acceptedAt then
                pending.acceptedAt = tick()
                pending.acceptedProof = acceptedProof
                pending.acceptanceCounted = true
                State.obbyFiredSignature = tostring(pending.generation)
                    .. "|" .. tostring(pending.signature)
                State.obbyFailedSignature = nil
                UI.bumpActionCounter("obby", 1)
                State.armObbyWorldConfirmationTimeout(pending)
                State.obbyStartDiag(snapshot, "starting",
                    acceptedProof .. ":accepted-awaiting-world")
                return false
            end
        end
        if pending.acceptedAt then
            if tick() - pending.acceptedAt < 5.0 then
                State.obbyStartDiag(snapshot, "starting",
                    tostring(pending.acceptedProof or "accepted") .. ":awaiting-world")
                return false
            end
            State.restoreObbyCharacter()
            State.obbyState = "waitingReset"
            State.obbyFailedSignature = nil
            State.obbyStartDiag(snapshot, "accepted",
                tostring(pending.acceptedProof or "accepted") .. ":world-proof-optional")
            State.requestObbyWake("accepted-cleanup", false)
            return false
        end
        if not pending.dispatched then
            -- The direct server call is still in the primary transaction. Its
            -- retry timer starts only after a completed successful dispatch.
            State.obbyStartDiag(snapshot, "starting",
                pending.dispatchStarted and "primary-call-in-flight" or "preparing-start")
            return false
        end

        -- A new READY generation invalidates the prior pending start.
        if available == true and (cycleChanged
            or (State.obbyResetObserved and previousAvailability == false)) then
            State.restoreObbyCharacter()
            State.obbyState = "ready"
            State.obbyResetObserved = false
        elseif tick() - (pending.pendingSince or tick()) >= 2.0 then
            local nativeUnchanged = pending.beforeLastSummonedStart == nil
                or snapshot.nativeLastSummonedStart == pending.beforeLastSummonedStart
            local retryAllowed = pending.dispatched == true
                and (tonumber(pending.attempts) or 1) < 2
                and available == true and nativeUnchanged
                and snapshot.difficulty == pending.difficulty
                and (pending.toggleGeneration or 0) == (State.obbyToggleGeneration or 0)
            local startInfo = snapshot.remotes and snapshot.remotes.start
            if retryAllowed and startInfo then
                pending.attempts = 2
                pending.pendingSince = tick()
                pending.runningSignalEpoch = State.obbyRunningSignalEpoch or 0
                pending.worldAddedEpoch = State.obbyWorldAddedEpoch or 0
                pending.dispatchStarted = true
                local attempted, success, detail =
                    State.callResolvedRemote(startInfo, "Obby.Start", pending.difficulty)
                if State.obbyPendingStart ~= pending or State.closed
                    or not Settings.handleObstacleCourse
                    or pending.toggleGeneration ~= (State.obbyToggleGeneration or 0) then
                    return false
                end
                if attempted and success then
                    State.armObbyPendingTimeout(pending)
                    State.obbyStartDiag(snapshot, "starting", "controlled-retry-awaiting-confirmation")
                    return true
                end
                State.restoreObbyCharacter()
                State.obbyState = "waitingReset"
                State.obbyFailedSignature = tostring(pending.generation) .. "|" .. tostring(pending.signature)
                State.obbyStartDiag(snapshot, "blocked", "retry-error:" .. tostring(detail))
                return false
            end
            State.restoreObbyCharacter()
            State.obbyState = "waitingReset"
            State.obbyFailedSignature = tostring(pending.generation) .. "|" .. tostring(pending.signature)
            State.obbyStartDiag(snapshot, "blocked", retryAllowed
                and "retry-path-missing" or "start-unconfirmed-after-retry")
            return false
        else
            State.obbyStartDiag(snapshot, "starting", "awaiting-running-confirmation")
            return false
        end
    end

    if State.obbyState == "running" or State.obbyBusy then
        if snapshot.phase == "RUNNING" then
            State.obbyLastAvailability = false
            State.obbyResetObserved = true
            if State.obbyCompletion then State.obbyCompletion.sawRunning = true end
            return false
        end
        if available == true and State.obbyBusy and State.obbyCompletionToken
            and (State.obbyResetObserved or cycleChanged) then
            -- RUNNING -> new READY is a proven reset even without cooldown UI.
            State.finishObbyCompletion(State.obbyCompletionToken, nil, "server-returned-ready")
        elseif explicitUnavailable and State.obbyBusy and State.obbyCompletionToken
            and State.obbyCompletion and State.obbyCompletion.sawRunning then
            -- The server left RUNNING without a resolvable endpoint.  This is an
            -- observed completion/reset transition; clean up locally and never
            -- invent or send a finish Remote.
            State.finishObbyCompletion(State.obbyCompletionToken, nil, "server-left-running")
        end
        return false
    end

    if State.obbyState == "completed" then State.obbyState = "waitingReset" end
    if State.obbyState == "waitingReset" then
        if explicitUnavailable then return false end
        if available == true and (State.obbyResetObserved or cycleChanged
            or previousAvailability == false) then
            State.obbyState = "ready"
            State.obbyResetObserved = false
            State.obbyFailedSignature = nil
            State.obbyStartDiag(snapshot, "rearmed", reason)
        else
            return false
        end
    end

    if available ~= true then
        State.obbyStartDiag(snapshot, "blocked", available == false and reason or "availability-unknown")
        return false
    end

    local positiveEdge = previousAvailability ~= true or cycleChanged
    State.obbyLastAvailability = true
    if positiveEdge then
        State.obbyAvailabilityGeneration = (State.obbyAvailabilityGeneration or 0) + 1
        State.obbyLastReadyCycle = cycle
        State.obbyFailedSignature = nil
        State.obbyState = "ready"
    elseif State.obbyLastReadyCycle == nil and cycle ~= nil then
        State.obbyLastReadyCycle = cycle
    end
    local generation = State.obbyAvailabilityGeneration or 0
    if State.obbyAttemptedGeneration == generation then
        State.obbyStartDiag(snapshot, "blocked", "generation-already-attempted")
        return false
    end
    local attemptSignature = tostring(generation) .. "|" .. signature
    if State.obbyFailedSignature == attemptSignature then
        State.obbyStartDiag(snapshot, "blocked", "failed-attempt-awaiting-state-change")
        return false
    end
    if not snapshot.difficulty then
        State.obbyStartDiag(snapshot, "blocked", "selected-difficulty-locked:"
            .. tostring(snapshot.selectedReason or "difficulty-unknown"))
        return false
    end

    local startInfo = snapshot.remotes and snapshot.remotes.start
    if not startInfo then
        State.obbyStartDiag(snapshot, "blocked", "start-path-missing")
        return false
    end
    if snapshot.readyAt ~= nil and State.obbyLastAttemptedReadyAt == snapshot.readyAt then
        State.obbyStartDiag(snapshot, "blocked", "readyAt-already-attempted")
        return false
    end

    local toggleGeneration = State.obbyToggleGeneration or 0
    local beforeRunningSignal = State.obbyRunningSignalEpoch or 0
    local beforeWorldAdded = State.obbyWorldAddedEpoch or 0
    local beforeEndpoint, _, beforeModel = State.resolveObbyEndpoint(snapshot)
    local root = getRoot()
    local pending = {
        generation = generation,
        signature = signature,
        readyAt = snapshot.readyAt,
        difficulty = snapshot.difficulty,
        attempts = 1,
        pendingSince = tick(),
        toggleGeneration = toggleGeneration,
        beforeLastSummonedStart = snapshot.nativeLastSummonedStart,
        runningSignalEpoch = beforeRunningSignal,
        worldAddedEpoch = beforeWorldAdded,
        worldModel = beforeModel,
        worldEndpoint = beforeEndpoint,
        root = root,
        character = player.Character,
        original = root and root.CFrame or nil,
        characterMoved = false,
    }
    State.obbyPendingStart = pending
    State.obbyState = "starting"
    State.obbyResetObserved = false

    -- The official client checks proximity only to expose its popup. The server
    -- request itself is Events.StartObby(difficulty); no character movement or
    -- ProximityPrompt state is part of that contract. Revalidate replica state
    -- immediately, then dispatch directly from the player's current position.
    local freshSnapshot = State.buildObbySnapshot(gameData())
    State.lastObbySnapshot = freshSnapshot
    local stillAvailable = State.obbyAvailability(freshSnapshot)
    if stillAvailable ~= true or freshSnapshot.difficulty ~= pending.difficulty
        or tostring(freshSnapshot.cycleGeneration) ~= tostring(snapshot.cycleGeneration)
        or tonumber(freshSnapshot.readyAt) ~= tonumber(snapshot.readyAt) then
        State.obbyPendingStart = nil
        State.obbyFailedSignature = nil
        if stillAvailable == true then
            State.obbyState = "idle"
            State.requestObbyWake("pre-dispatch-state-changed", false)
        elseif stillAvailable == false then
            State.obbyState = "waitingReset"
        else
            State.obbyState = "idle"
        end
        State.obbyStartDiag(freshSnapshot, "blocked", "availability-changed-before-start")
        return false
    end
    snapshot = freshSnapshot
    pending.dispatchStarted = true
    local attempted, success, detail =
        State.callResolvedRemote(startInfo, "Obby.Start", snapshot.difficulty)
    if attempted and success then
        State.obbyAttemptedGeneration = generation
        State.obbyLastAttemptedReadyAt = snapshot.readyAt
    end
    if State.closed or not Settings.handleObstacleCourse
        or toggleGeneration ~= (State.obbyToggleGeneration or 0) then
        -- Do not recreate STARTING after an InvokeServer that outlived OFF/ON.
        -- obbyAttemptedGeneration remains latched so this dispatched generation
        -- cannot be sent twice when the feature is enabled again.
        if State.obbyPendingStart == pending then State.restoreObbyCharacter() end
        return false
    end
    if State.obbyPendingStart ~= pending or State.obbyState ~= "starting" then
        return State.obbyState == "running" or State.obbyBusy
    end
    if not attempted or not success then
        State.restoreObbyCharacter()
        State.obbyState = "ready"
        State.obbyFailedSignature = attemptSignature
        State.obbyStartDiag(snapshot, "blocked", "start-error:" .. tostring(detail))
        return false
    end

    pending.dispatched = true
    pending.pendingSince = tick()
    State.armObbyPendingTimeout(pending)
    State.obbyStartDiag(snapshot, "starting", "request-dispatched-awaiting-running")
    State.requestObbyWake("post-start-dispatch")
    return true
end

State.ensureServerTimeAnchor = function()
    local environment = _G
    if type(getgenv) == "function" then
        local ok, candidate = pcall(getgenv)
        if ok and type(candidate) == "table" then environment = candidate end
    end
    if type(environment) ~= "table" then environment = {} end
    local jobId = tostring(game.JobId or "")
    local record = rawget(environment, "MergeShopServerTimeAnchor")
    if type(record) ~= "table" or tostring(record.jobId or "") ~= jobId
        or tonumber(record.joinedAtUnixMs) == nil then
        record = {
            jobId = jobId,
            joinedAtUnixMs = DateTime.now().UnixTimestampMillis
                - math.floor((tonumber(Services.Workspace.DistributedGameTime) or 0) * 1000),
        }
        environment.MergeShopServerTimeAnchor = record
    end
    State.serverTimeAnchor = record
    return record
end

State.serverElapsedSeconds = function()
    local record = State.serverTimeAnchor or State.ensureServerTimeAnchor()
    local joinedAt = tonumber(record and record.joinedAtUnixMs)
    if not joinedAt then return 0 end
    return math.max(0, math.floor((DateTime.now().UnixTimestampMillis - joinedAt) / 1000))
end

State.formatTimeInServer = function(seconds)
    seconds = math.max(0, math.floor(tonumber(seconds) or 0))
    if seconds < 60 then return tostring(seconds) .. "s" end
    if seconds < 3600 then
        return string.format("%dm %02ds", math.floor(seconds / 60), seconds % 60)
    end
    if seconds < 86400 then
        return string.format("%dh %02dm", math.floor(seconds / 3600),
            math.floor((seconds % 3600) / 60))
    end
    return string.format("%dd %dh", math.floor(seconds / 86400),
        math.floor((seconds % 86400) / 3600))
end

-- Currency value, leaderstats first, then the replicated wallet buckets.
function Stats.currencyStat(primary, ...)
    local ls = leaderStat(primary, ...)
    if ls ~= nil then
        return ls
    end
    local d = gameData()
    if not d then
        return nil
    end
    for _, key in ipairs({ "Currencies", "Currency", "Wallet", "Resources", "Stats" }) do
        local bucket = d[key]
        local n = normNumber(caseValue(bucket, primary))
        if n ~= nil then
            return n
        end
        for _, alias in ipairs({ ... }) do
            n = normNumber(caseValue(bucket, alias))
            if n ~= nil then
                return n
            end
        end
    end
    return nil
end

Stats.LIVE_CURRENCIES = {
    { key = "energy", spent = "energySpent", names = { "Energy", "energy" } },
    { key = "coins", spent = "coinsSpent", names = { "Coins", "coins", "Gold" } },
    { key = "gems", spent = "gemsSpent", names = { "Gems", "gems", "Diamond" } },
}

-- Writes a stat label only when its text really changes; spent values count
-- up smoothly instead of jumping.
function Stats.setLabel(key, text, animateTo)
    local label = UI.stats[key]
    if not label then return end
    State.statTexts = State.statTexts or {}
    if animateTo ~= nil and UI.animateNumber then
        if State.statTexts[key] ~= animateTo then
            State.statTexts[key] = animateTo
            UI.animateNumber(label, animateTo)
        end
        return
    end
    text = text ~= nil and tostring(text) or "N/A"
    if State.statTexts[key] ~= text then
        State.statTexts[key] = text
        UI.setVisualProperty(label, "Text", text)
    end
end

-- Event-driven, real-time balance + spent tracking. Every observed decrease is
-- counted as spent the moment it replicates (taps, builds, merchant buys), so
-- the Spent rows rise live. Coalesced to one pass per frame; a light 2 s poll
-- in the stats worker only covers a missed signal.
function Stats.refreshLive(reason)
    if State.closed then return end
    local profile = Stats.userProfile()
    State.liveLast = State.liveLast or {}
    State.sessionSpent = State.sessionSpent or { energySpent = 0, coinsSpent = 0, gemsSpent = 0 }
    local changed = false
    for _, spec in ipairs(Stats.LIVE_CURRENCIES) do
        local current = tonumber(Stats.currencyStat(unpackArgs(spec.names)))
        if current ~= nil then
            local last = State.liveLast[spec.key]
            if last ~= nil and current < last then
                local amount = last - current
                profile[spec.spent] = (tonumber(profile[spec.spent]) or 0) + amount
                State.sessionSpent[spec.spent] = (State.sessionSpent[spec.spent] or 0) + amount
                changed = true
            end
            State.liveLast[spec.key] = current
        end
        Stats.setLabel(spec.key, current ~= nil and UI.formatNumber(current) or nil)
        Stats.setLabel(spec.spent, nil, math.floor(tonumber(profile[spec.spent]) or 0))
        local session = math.floor(State.sessionSpent[spec.spent] or 0)
        Stats.setLabel(spec.spent .. "Detail", session > 0 and ("+" .. UI.formatNumber(session) .. " session") or "")
    end
    -- Keep the old per-currency baselines in step for code that still reads them.
    State.lastEnergy = State.liveLast.energy or State.lastEnergy
    State.lastCoins = State.liveLast.coins or State.lastCoins
    State.lastGems = State.liveLast.gems or State.lastGems
    Stats.setLabel("sessionMerges", UI.formatNumber(State.sessionMerges or 0))
    Stats.setLabel("runtime", Stats.formatTimeSpan(profile.runtimeSeconds))
    if changed then Stats.markDirty() end
end

function Stats.requestRefresh(reason)
    if State.closed or State.statsRefreshQueued then return end
    State.statsRefreshQueued = true
    task.defer(function()
        State.statsRefreshQueued = false
        if State.closed then return end
        Stats.refreshLive(reason)
    end)
end

-- leaderstats values replicate on their own; listen to the currency ones.
function Stats.watchLeaderstats()
    if State.leaderstatsWatched or not player then return end
    State.leaderstatsWatched = true
    local wanted = { energy = true, coins = true, gold = true, gems = true, diamond = true }
    local watched = setmetatable({}, { __mode = "k" })
    local function watchValue(value)
        if watched[value] or not value:IsA("ValueBase") then return end
        if not wanted[tostring(value.Name):lower()] then return end
        watched[value] = true
        UI.trackConnection(value.Changed:Connect(function()
            Stats.requestRefresh("leaderstats")
        end))
    end
    local function watchFolder(folder)
        for _, child in ipairs(folder:GetChildren()) do watchValue(child) end
        UI.trackConnection(folder.ChildAdded:Connect(function(child)
            watchValue(child)
            Stats.requestRefresh("leaderstats-added")
        end))
    end
    local folder = player:FindFirstChild("leaderstats")
    if folder then watchFolder(folder) end
    UI.trackConnection(player.ChildAdded:Connect(function(child)
        if child.Name == "leaderstats" then watchFolder(child) end
    end))
end

function Stats.update()
    if State.closed then
        return
    end
    if tick() - State.lastStatsUpdate < 1.0 then
        return
    end
    State.lastStatsUpdate = tick()
    Stats.saveRuntimeProgress(false)
    -- The Home "Time" row is owned by the dedicated one-second ui-clock worker.
    Stats.refreshLive("poll")
end

function Daily.rememberRemote(remote)
    if not Daily.isRemote(remote) then
        return nil
    end
    if Data.Events then
        Data.Events.ClaimDaily = remote
    end
    return remote
end

function Daily.stateKeyRelevant(key)
    key = tostring(key or ""):lower()
    if key:find("daily", 1, true) or key:find("login", 1, true)
        or key:find("prize", 1, true) or key:find("gift", 1, true)
        or key:find("streak", 1, true) then
        return true
    end
    if key:find("reward", 1, true)
        and (key:find("claim", 1, true) or key:find("daily", 1, true) or key:find("login", 1, true)) then
        return true
    end
    if key:find("claim", 1, true)
        and (key:find("daily", 1, true) or key:find("login", 1, true) or key:find("gift", 1, true)) then
        return true
    end
    return false
end

function Daily.stateValueTrackable(path)
    path = tostring(path or ""):lower()
    return not (path:find("countdown", 1, true)
        or path:find("cooldown", 1, true)
        or path:find("timeleft", 1, true)
        or path:find("timer", 1, true)
        or path:find("remaining", 1, true)
        or path:find("seconds", 1, true))
end

function Daily.nativeSnapshot(data)
    local rewards = type(data) == "table" and data.Rewards
    local node = type(rewards) == "table" and rewards.Daily
    local definitions = type(Data.RewardInfo) == "table" and Data.RewardInfo.DailyRewards
    if type(node) ~= "table" or type(node.Claimed) ~= "table" or type(definitions) ~= "table" then return nil end
    local position, streak = tonumber(node.Position), tonumber(node.Streak)
    if not position or not streak or position < 1 or position % 1 ~= 0 or streak < 0 or streak % 1 ~= 0 then return nil end
    local snapshot = {position=position, streak=streak, day=node.LastStreakDay, claimed={}, slots={}, evidence={}}
    local parts = {tostring(position), tostring(streak), tostring(node.LastStreakDay)}
    for slot = 1, math.clamp(#definitions - position + 1, 0, 7) do
        local claimed = node.Claimed[slot]
        if claimed == nil then claimed = node.Claimed[tostring(slot)] end
        if claimed ~= nil and type(claimed) ~= "boolean" then return nil end
        snapshot.claimed[slot] = claimed == true
        parts[#parts + 1] = claimed and "1" or "0"
        if not claimed and position + slot - 1 <= streak then
            snapshot.slots[#snapshot.slots + 1] = slot
            snapshot.evidence[slot] = "Rewards.Daily:Position+slot-1<=Streak;not Claimed"
        end
    end
    snapshot.signature = table.concat(parts, "|")
    return snapshot
end

function Daily.syncNativeCycle(snapshot)
    local previous = State.dailyNativeSnapshot
    if previous and (previous.position ~= snapshot.position or previous.day ~= snapshot.day
        or snapshot.streak < previous.streak) then
        State.dailyTriedSlots = {}
        State.dailyClaimAttempts = {}
        State.dailyHadClaimable = false
        State.dailyPositiveIdentity = nil
    elseif previous then
        for slot, claimed in pairs(snapshot.claimed) do
            if previous.claimed[slot] and not claimed and State.dailyTriedSlots then
                State.dailyTriedSlots[slot] = nil
                if State.dailyClaimAttempts then State.dailyClaimAttempts[slot] = nil end
            end
        end
    end
    for slot, claimed in pairs(snapshot.claimed) do
        if claimed and State.dailyClaimAttempts then State.dailyClaimAttempts[slot] = nil end
    end
    State.dailyNativeSnapshot = snapshot
end

function Daily.cancelWake()
    State.dailyWakeGeneration = (State.dailyWakeGeneration or 0) + 1
    State.cancelTaskField("dailyWakeTask")
    State.cancelTaskField("dailyRecoveryTask")
    State.cancelTaskField("dailyRetryTask")
    State.dailyRetryDue = nil
    State.dailyWakePending = false
end

function Daily.requestWake(reason)
    if State.closed or not State.running or not Settings.dailyReward then return false end
    if State.dailyBurstActive then State.dailyWakePending = true; return true end
    if State.dailyWakeTask then return true end
    local generation = State.dailyWakeGeneration or 0
    State.dailyWakeTask = task.defer(function()
        State.dailyWakeTask = nil
        if generation ~= (State.dailyWakeGeneration or 0) or State.closed or not State.running
            or not Settings.dailyReward then return end
        State.dailyWakePending = false
        local ok, err = pcall(Daily.claimSweep)
        if not ok then UI.log("[Daily] " .. tostring(err), "Daily", "WARN") end
        local native = Daily.nativeSnapshot(gameData())
        if native then
            -- Native replica is authoritative; no recurring UI scan/poll task.
            State.cancelTaskField("dailyRecoveryTask")
        elseif not State.dailyRecoveryTask then
            -- Unknown schema only: bounded recovery until data/UI is available.
            State.dailyRecoveryTask = task.delay(30, function()
                State.dailyRecoveryTask = nil
                Daily.requestWake("missing-data-recovery")
            end)
        end
    end)
    return true
end

function Daily.stateSignature()
    local data = gameData()
    local native = Daily.nativeSnapshot(data)
    if native then return native.signature end
    if type(data) ~= "table" then
        return nil
    end

    local parts = {}
    local seen = {}
    local visited = 0
    local maxVisited = 350
    local maxPerTable = 120

    local function addPart(path, value)
        local valueType = type(value)
        if valueType == "string" or valueType == "number" or valueType == "boolean" then
            parts[#parts + 1] = path .. "=" .. tostring(value)
        end
    end

    local function visit(value, path, depth, relevant)
        if visited >= maxVisited or depth > 5 then
            return
        end

        if type(value) ~= "table" then
            if relevant then
                addPart(path, value)
            end
            return
        end

        if seen[value] then
            return
        end
        seen[value] = true
        visited = visited + 1

        local scanned = 0
        for key, child in pairs(value) do
            scanned = scanned + 1
            if scanned > maxPerTable or visited >= maxVisited then
                break
            end

            local keyText = tostring(key)
            local childPath = path == "" and keyText or (path .. "." .. keyText)
            local childRelevant = relevant or Daily.stateKeyRelevant(keyText)

            if type(child) == "table" then
                if childRelevant or depth < 3 then
                    visit(child, childPath, depth + 1, childRelevant)
                end
            elseif childRelevant and Daily.stateValueTrackable(childPath) then
                addPart(childPath, child)
            end
        end
    end

    for _, key in ipairs({
        "DailyReward",
        "DailyRewards",
        "DailyPrize",
        "DailyPrizes",
        "DailyLogin",
        "LoginReward",
        "DailyGift",
        "DailyGifts",
        "DailyStreak",
        "LoginStreak",
        "ClaimedDaily",
        "ClaimedDailyReward",
        "ClaimedDailyRewards",
        "LastDailyClaim",
        "DailyRewardClaimed",
    }) do
        local value = caseValue(data, key)
        if value ~= nil and Daily.stateValueTrackable(key) then
            visit(value, key, 0, true)
        end
    end

    visit(data, "", 0, false)

    -- TimeChest is unrelated to daily-calendar state and is excluded.

    if #parts == 0 then
        return nil
    end
    table.sort(parts)
    return table.concat(parts, "|")
end

-- Diagnostics are capped and deduplicated per channel.
function Daily.stateDiag(text, key)
    if type(text) ~= "string" or text == "" then return end
    local store = State.dailyDiagLastByKey
    if not store then
        store = {}
        State.dailyDiagLastByKey = store
    end
    key = key or "general"
    if store[key] == text then return end
    if (State.dailyStateDiagCount or 0) >= 60 then return end
    store[key] = text
    State.dailyStateDiagCount = (State.dailyStateDiagCount or 0) + 1
    UI.log(text)
    -- Console mirror (same on-change + cap gate as the feed line): the census
    -- must be readable from F9 too, where remote-spy users actually look.
    print("[MergeShop]", text)
end

function Daily.resolveRemote()
    local cached = Data.Events and Data.Events.ClaimDaily
    if Daily.isRemote(cached) and cached.Parent and cached.Name == "ClaimDailyReward" then
        return Daily.rememberRemote(cached, "cache")
    elseif Data.Events then
        Data.Events.ClaimDaily = nil
    end

    local rs = Services.ReplicatedStorage
    local events = rs:FindFirstChild("Events")
    local remote = events and events:FindFirstChild("ClaimDailyReward")

    if not Daily.isRemote(remote) then
        return nil
    end

    return Daily.rememberRemote(remote, "exact")
end

-- Fast, game-specific route observed live.  Shape validation keeps the generic
-- fallback available if the game renames or redesigns the panel.
function Daily.resolveKnownPanelRoot()
    local cached = State.dailyContRoot
    if cached and cached.Parent and cached:IsDescendantOf(PlayerGui) then return cached end
    local node = PlayerGui
    for _, name in ipairs({ "ScreenGui", "Rewards", "Content", "DailyRewards", "RewardGrid" }) do
        node = node and node:FindFirstChild(name) or nil
    end
    if not (node and node:IsA("GuiObject")) then return nil end
    local tiles = 0
    for _, child in ipairs(node:GetChildren()) do
        if child:IsA("ImageButton") or child:IsA("TextButton") then tiles = tiles + 1 end
    end
    if tiles ~= 7 then return nil end
    State.dailyContRoot = node
    return node
end

-- Read-only PlayerGui signal for reward availability. Returns true only for a
-- clearly visible READY button, false only for explicit BLOCKED evidence, and
-- nil when the UI provides no proof either way.
-- Throttled + cached (>=3s) so it never scans buttons every loop, and it never
-- clicks. Merchant/vendor/shop/store/special-offer buttons are excluded so they
-- can never be mistaken for a reward. `kind` is "daily" or "spin".
State.rewardUiAvailable = function(kind)
    if kind ~= "spin" then return nil end
    local blocked
    local cache = getFeatureUiCache and getFeatureUiCache("spin", false)
    for _, button in ipairs((cache and cache.buttons) or {}) do
        local state, reason = State.spinButtonEvidence(button)
        if state == "READY" then return true, reason, button end
        if state == "BLOCKED" then blocked = reason end
    end
    if blocked then return false, blocked end
    return nil, "ui.no-action"
end

-- Read-only UI fallback returns proven slot positions; it never clicks or sends.
function Daily.findClaimableIndexesFromGui()
    if not PlayerGui or not Settings.dailyReward or State.closed then return {}, {} end
    local now = tick()
    -- Boot grace: during the first seconds PlayerGui is at its heaviest (loading
    -- screens, big panels still mounting) and a daily gift is never claimable
    -- that early anyway.
    if now - (State.bootedAt or 0) < 8.0 then
        return State.dailyGuiIdx or {}, State.dailyGuiEv or {}
    end
    local knownRoot = Daily.resolveKnownPanelRoot()
    if knownRoot and State.dailyWatchedRoot ~= knownRoot then Daily.watchPanel(knownRoot) end
    -- One scan at a time; UI dragging never pauses game automation.
    -- Focused rescans of a known panel are near-free: re-arm them at 2.0s for
    -- snappy claims. Full-tree walks (no panel located yet) start at 6s and back
    -- off while they keep finding NOTHING (6 -> 9 -> 13.5 -> 20s cap): on
    -- accounts whose panel is never seen the permanent 6s full-tree cadence was
    -- pure GC churn. Any tile/container sighting resets the backoff.
    local rearm
    if State.dailyContRoot then
        rearm = 15.0
    else
        rearm = math.min(20, 6.0 * (1.5 ^ (State.dailyScanIdleStreak or 0)))
    end
    if not State.dailyGuiScanBusy
        and (State.dailyGuiScanAt == nil or (now - State.dailyGuiScanAt) >= rearm) then
        State.dailyGuiScanBusy = true
        task.spawn(function()
            local okScan, scanErr = pcall(Daily.runGuiScan)
            State.dailyGuiScanBusy = false
            State.dailyGuiScanAt = tick()
            if not okScan then
                if (State.dailyGuiScanErrorCount or 0) < 3 then
                    State.dailyGuiScanErrorCount = (State.dailyGuiScanErrorCount or 0) + 1
                    UI.log("[DailyGuiScan] " .. tostring(scanErr), "Daily", "ERROR")
                end
            elseif not State.closed and State.running and Settings.dailyReward
                and State.dailyGuiIdx and #State.dailyGuiIdx > 0
                and not State.dailyBurstActive then
                -- A fresh scan just published claimable slots: claim NOW instead
                -- of waiting for the next 1.25s loop tick. claimSweep re-verifies
                -- everything (state first, anti-refire key, burst guard), so this
                -- only removes latency, never adds a fire path.
                pcall(Daily.claimSweep)
            end
        end)
    end
    return State.dailyGuiIdx or {}, State.dailyGuiEv or {}
end

function Daily.walkCapped(root, cap, visitor)
    if not root then return 0 end
    local stack, visited = root:GetChildren(), 0
    while #stack > 0 and visited < (cap or 100) do
        local obj = table.remove(stack)
        visited = visited + 1
        if visitor(obj) == false then break end
        local children = obj:GetChildren()
        for i = #children, 1, -1 do stack[#stack + 1] = children[i] end
    end
    return visited
end

function Daily.clearPanelWatch(clearRoot)
    for _, conn in ipairs(State.dailyRootConnections or {}) do
        UI.removeTrackedConnection(conn)
        pcall(function() conn:Disconnect() end)
    end
    State.dailyRootConnections = nil
    State.dailyWatchedRoot = nil
    if clearRoot then State.dailyContRoot = nil end
end

function Daily.watchPanel(root)
    if not root or State.dailyWatchedRoot == root then return end
    Daily.clearPanelWatch(false)
    State.dailyWatchedRoot = root
    State.dailyRootConnections = {}
    local function watch(signal, callback)
        local conn = UI.trackConnection(signal:Connect(callback))
        State.dailyRootConnections[#State.dailyRootConnections + 1] = conn
    end
    local function invalidate()
        State.dailyGuiScanAt = nil
        State.dailyGuiNegativeAt = nil
        State.dailyGuiUnavailableSlots = {}
        if not root.Parent or not root:IsDescendantOf(PlayerGui) then Daily.clearPanelWatch(true) end
        if Settings.dailyReward and not State.dailyGuiInvalidationQueued then
            State.dailyGuiInvalidationQueued = true
            task.defer(function()
                State.dailyGuiInvalidationQueued = false
                if not State.closed and Settings.dailyReward then
                    Daily.requestWake("ui-change")
                end
            end)
        end
    end
    local function watchObject(obj)
        if not obj or not obj.Parent then return end
        if obj:IsA("GuiObject") then watch(obj:GetPropertyChangedSignal("Visible"), invalidate) end
        if obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
            watch(obj:GetPropertyChangedSignal("Text"), invalidate)
        end
    end
    watch(root.AncestryChanged, invalidate)
    watch(root.DescendantAdded, function(obj)
        watchObject(obj)
        invalidate()
    end)
    watch(root.DescendantRemoving, invalidate)
    watchObject(root)
    local watched = 0
    for _, obj in ipairs(root:GetDescendants()) do
        if watched >= 180 then break end
        if obj:IsA("GuiObject") then
            watched = watched + 1
            watchObject(obj)
        end
    end
    local node, hops = root.Parent, 0
    while node and hops < 8 do
        if node:IsA("GuiObject") then watch(node:GetPropertyChangedSignal("Visible"), invalidate) end
        if node:IsA("ScreenGui") then watch(node:GetPropertyChangedSignal("Enabled"), invalidate); break end
        node, hops = node.Parent, hops + 1
    end
end

-- PlayerGui scanning yields between slices and publishes only complete results.
function Daily.runGuiScan()
    if not PlayerGui or not Settings.dailyReward or State.closed then return end
    local perfCpu = 0
    local perfSliceMax = 0
    local perfSliceStarted = Settings.perfDiag and os.clock() or nil

    -- Tri-state visibility for tile/container discovery:
    --   "open"   = obj and every ancestor visible, ScreenGui enabled (on screen);
    --   "closed" = readable CLOSED panel -- exactly ONE hidden step in the chain
    --              (one hidden ancestor frame, or only the ScreenGui disabled):
    --              the two shapes a closed-but-populated panel actually takes;
    --   false    = hidden deeper (2+ hidden ancestors) or inside a container
    --              named like designer storage (template/asset/...), which is
    --              never a panel.
    -- Closed-panel reading is what auto-claimed the gift on progressed accounts
    -- (their panel replicates live check/marker state even while closed); the
    -- resolution below only trusts closed evidence through the strict structural
    -- models, so a never-populated designer-default panel ("!" on all 7 tiles)
    -- still claims nothing.
    local function visible(obj)
        local node, hops, hidden = obj, 0, 0
        while node and hops < 20 do
            if node:IsA("ScreenGui") then
                if node.Enabled == false then
                    hidden = hidden + 1
                    local gn = node.Name:lower()
                    if gn:find("template", 1, true) or gn:find("asset", 1, true)
                        or gn:find("sample", 1, true) or gn:find("storage", 1, true) then
                        return false
                    end
                end
                if hidden == 0 then return "open" end
                if hidden == 1 then return "closed" end
                return false
            end
            if node:IsA("GuiObject") and node.Visible == false then
                hidden = hidden + 1
                if hidden > 1 then return false end
                local hn = node.Name:lower()
                if hn:find("template", 1, true) or hn:find("asset", 1, true)
                    or hn:find("sample", 1, true) or hn:find("storage", 1, true) then
                    return false
                end
            end
            node = node.Parent
            hops = hops + 1
        end
        return false
    end

    -- Visibility of obj up to a known-visible root: a marker buried inside a
    -- hidden subframe of an on-screen tile is NOT on screen. Field case: with
    -- the panel CLOSED, every tile's own-Visible "!" read as a claim marker
    -- (designer default state), while the live panel shows it only where due.
    local function visibleWithin(obj, root)
        local node, hops = obj, 0
        while node and node ~= root and hops < 12 do
            if node:IsA("GuiObject") and node.Visible == false then return false end
            node = node.Parent
            hops = hops + 1
        end
        return true
    end

    local function nameHas(obj, tokens)
        local n = obj.Name and obj.Name:lower() or ""
        for _, t in ipairs(tokens) do
            if n:find(t, 1, true) then return true end
        end
        return false
    end

    -- Marker name tokens. CHECK is tested first so "Claimed" can never read as a claim.
    local CHECK_NAMES = { "check", "tick", "claimed", "collected", "complete",
        "done", "received", "redeemed", "greentick", "greenmark" }
    local CLAIM_NAMES = { "exclam", "exclaim", "notif", "alert", "reddot",
        "redmark", "redicon", "claimicon", "claimmark", "attention" }

    -- Strict red / green color tests (deliberate markers; default white tint never matches).
    local function isRed(c) return c and c.R > 0.62 and c.G < 0.42 and c.B < 0.42 end
    local function isGreen(c) return c and c.G > 0.55 and c.R < 0.55 and c.B < 0.55 end

    -- A marker that is on screen but fully faded out is NOT a marker: many UIs
    -- keep a permanent "claimed" checkmark in every tile and only tween its
    -- transparency in when the day is actually claimed. Name/color matching
    -- alone misread those as claimed (field log: all 7 slots check=1 with a
    -- gift actually pending). Image/text transparency >= 0.85 = invisible.
    local function fadedOut(obj)
        if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
            local ok, v = pcall(function() return obj.ImageTransparency end)
            return ok and type(v) == "number" and v >= 0.85
        end
        if obj:IsA("TextLabel") or obj:IsA("TextButton") then
            local ok, v = pcall(function() return obj.TextTransparency end)
            return ok and type(v) == "number" and v >= 0.85
        end
        return false
    end

    -- Read-only marker classification of one object: "check", "claim", or nil.
    local function markerKind(obj)
        if not obj:IsA("GuiObject") or obj.Visible == false then return nil end
        if fadedOut(obj) then return nil end
        if nameHas(obj, CHECK_NAMES) then return "check" end
        if nameHas(obj, CLAIM_NAMES) then return "claim" end
        if obj:IsA("TextLabel") or obj:IsA("TextButton") then
            local ok, txt = pcall(function() return obj.Text end)
            if ok and type(txt) == "string" then
                if txt:find("\226\156\148", 1, true) or txt:find("\226\156\147", 1, true) then
                    return "check"                      -- check glyph U+2714 / U+2713
                end
                if txt:find("!", 1, true) then return "claim" end
            end
        end
        if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
            local okc, col = pcall(function() return obj.ImageColor3 end)
            if okc then
                if isGreen(col) then return "check" end
                if isRed(col) then return "claim" end
            end
        end
        return nil
    end

    -- Count "Day N" labels in a container (capped on both day-labels and nodes scanned) so
    -- we can tell a single-day tile from the whole multi-tile grid without a heavy scan.
    local function dayLabelCount(container, cap, nodeCap)
        local n = 0
        Daily.walkCapped(container, nodeCap, function(d)
            if d:IsA("TextLabel") or d:IsA("TextButton") then
                local okt, t = pcall(function() return d.Text end)
                if okt and type(t) == "string" and t:upper():match("DAY%s*%d+") then
                    n = n + 1
                    if n >= cap then return false end
                end
            end
        end)
        return n
    end

    -- Require an enabled claim action; reject claimed/locked text first.
    local CLAIM_BUTTON_WORDS = { "CLAIM", "COLLECT", "TAKE", "RECEIVE", "GET", "REDEEM", "OPEN", "FREE" }
    local CLAIM_BLOCK_WORDS = { "CLAIMED", "COLLECTED", "RECEIVED", "TAKEN", "REDEEMED",
        "OPENED", "LOCKED", "DISABLED", "EXPIRED" }

    -- Action text of a button. TextButton: its own Text. ImageButton: it has no
    -- .Text property, so combine the text of a small capped set of descendant
    -- labels (real games keep the action label in a child TextLabel).
    local function buttonActionText(obj)
        if obj:IsA("TextButton") then
            local ok, txt = pcall(function() return obj.Text end)
            if ok and type(txt) == "string" then
                return txt
            end
            return ""
        end
        local combined = ""
        Daily.walkCapped(obj, 20, function(child)
            if child:IsA("TextLabel") or child:IsA("TextButton") then
                local okt, t = pcall(function() return child.Text end)
                if okt and type(t) == "string" and t ~= "" then
                    combined = combined .. " " .. t
                end
            end
        end)
        return combined
    end

    local function isClaimButton(obj)
        if not (obj:IsA("TextButton") or obj:IsA("ImageButton")) then return false end
        if obj.Visible == false or obj.Active == false then return false end
        local up = buttonActionText(obj):upper()
        for _, w in ipairs(CLAIM_BLOCK_WORDS) do
            if up:find(w, 1, true) then return false end
        end
        for _, w in ipairs(CLAIM_BUTTON_WORDS) do
            if up:find(w, 1, true) then return true end
        end
        -- A visible, enabled button NAMED like a claim action counts even when
        -- its visible text is empty (icon-only claim buttons).
        local nm = tostring(obj.Name or ""):lower()
        if nm:find("claim", 1, true) or nm:find("collect", 1, true) then
            return true
        end
        return false
    end

    -- A text that IS a ticking countdown ("23:59", "23h 59m", "45m", "30s"):
    -- inside a tile it is hard evidence the gift is time-locked, NOT claimable
    -- (the next gift unlocks ~24h after the last claim and the panel shows the
    -- wait). Quantities ("x3"), day labels ("Day 5") and bare numbers never match.
    local function timerishText(s)
        s = tostring(s or ""):upper()
        if s:match("^%s*%d+%s*:%s*%d+%s*$") or s:match("^%s*%d+%s*:%s*%d+%s*:%s*%d+%s*$") then
            return true
        end
        if s:match("^%s*%d+%s*H%s*$") or s:match("^%s*%d+%s*M%s*$") or s:match("^%s*%d+%s*S%s*$") then
            return true
        end
        if s:match("^%s*%d+%s*H%s*%d+%s*M%s*$") or s:match("^%s*%d+%s*M%s*%d+%s*S%s*$") then
            return true
        end
        return false
    end

    -- Scan a single-tile container's descendants (capped) for claim markers, claimed
    -- (check) markers, a real claim button and a ticking countdown. The container
    -- ITSELF is classified first: clickable-tile UIs make the whole tile the claim
    -- button, and the tile's own name/text can carry the marker.
    local function tileMarkers(container, cap)
        local hasClaim, hasCheck, hasButton, hasTimer = false, false, false, false
        local selfKind = markerKind(container)
        if selfKind == "check" then
            return false, true, false, false
        elseif selfKind == "claim" then
            hasClaim = true
        end
        if isClaimButton(container) then
            hasButton = true
        end
        local n = 0
        Daily.walkCapped(container, cap, function(d)
            n = n + 1
            -- Matches must be ON SCREEN within the tile (climb gate paid only
            -- on actual matches, so the cap stays cheap).
            local kind = markerKind(d)
            if kind and not visibleWithin(d, container) then
                kind = nil
            end
            if kind == "check" then
                hasCheck = true
                return false                        -- claimed tile: check overrides, stop
            elseif kind == "claim" then
                hasClaim = true
            end
            if not hasTimer and (d:IsA("TextLabel") or d:IsA("TextButton")) and d.Visible then
                local okt, txt = pcall(function() return d.Text end)
                if okt and timerishText(txt) and visibleWithin(d, container) then
                    hasTimer = true
                end
            end
            if not hasButton and isClaimButton(d) and visibleWithin(d, container) then
                hasButton = true
            end
        end)
        return hasClaim, hasCheck, hasButton, hasTimer
    end

    -- Feed lines stay readable; 420 keeps a full 7-slot census + container path
    -- with no truncation (the field log lost slots 6-7, exactly the ones that
    -- carried the claim evidence).
    local function diagLine(text)
        if #text > 420 then return text:sub(1, 417) .. "..." end
        return text
    end

    -- Short ancestor path of a node (last hops up to PlayerGui), so a census
    -- names WHICH container matched instead of leaving it opaque.
    local function guiPath(inst)
        local parts, node, hops = {}, inst, 0
        while node and node ~= PlayerGui and hops < 24 do
            table.insert(parts, 1, tostring(node.Name))
            node = node.Parent
            hops = hops + 1
        end
        while #parts > 5 do
            table.remove(parts, 1)
        end
        local s = table.concat(parts, ".")
        if #s > 80 then s = "..." .. s:sub(-77) end
        return s
    end

    -- Compact content dump of one tile (first descendants: names + short texts;
    -- ~hid = Visible false, ~faded = fully transparent). Emitted when a census
    -- finds tiles but nothing claimable, so the real panel structure shows up in
    -- the feed/F9 instead of staying opaque -- the next detection fix can then
    -- be grounded in data, never in guesses.
    -- Pure layout/decoration classes carry no detection evidence: skipping them
    -- leaves the dump budget to the labels/buttons/icons that actually matter.
    local DUMP_SKIP_CLASS = {
        UICorner = true, UIStroke = true, UIGradient = true, UIPadding = true,
        UIListLayout = true, UIGridLayout = true, UITableLayout = true,
        UIPageLayout = true, UIAspectRatioConstraint = true, UIScale = true,
        UISizeConstraint = true, UITextSizeConstraint = true, UIFlexItem = true,
    }
    local function tileContentDump(inst)
        local parts = {}
        Daily.walkCapped(inst, 120, function(d)
                if #parts >= 16 then return false end
                if not DUMP_SKIP_CLASS[d.ClassName] then
                    local piece = d.ClassName .. ":" .. tostring(d.Name)
                    if d:IsA("TextLabel") or d:IsA("TextButton") then
                        local okt, t = pcall(function() return d.Text end)
                        if okt and type(t) == "string" and t ~= "" then
                            if #t > 14 then t = t:sub(1, 14) end
                            piece = piece .. "=\"" .. t .. "\""
                        end
                    elseif d:IsA("ImageLabel") or d:IsA("ImageButton") then
                        -- Non-white tint = likely a state cue (greyed-out lock,
                        -- saturated "today"): the disambiguator when every tile
                        -- carries the same marker icon.
                        local okc, col = pcall(function() return d.ImageColor3 end)
                        if okc and col and (col.R < 0.98 or col.G < 0.98 or col.B < 0.98) then
                            piece = piece .. string.format("~c(%d,%d,%d)",
                                math.floor(col.R * 255 + 0.5),
                                math.floor(col.G * 255 + 0.5),
                                math.floor(col.B * 255 + 0.5))
                        end
                    end
                    if d:IsA("GuiObject") and d.Visible == false then
                        piece = piece .. "~hid"
                    elseif fadedOut(d) then
                        piece = piece .. "~faded"
                    end
                    parts[#parts + 1] = piece
                end
        end)
        return table.concat(parts, " ")
    end

    -- The 7 visual slots: among one container's visible GuiObject children, a
    -- same-class group of EXACTLY 7 near-uniform-size members. Other children
    -- (titles, close buttons, decorations, layout helpers) are ignored, so a
    -- real Daily panel with extra chrome around its 7 tiles still qualifies.
    -- Reuses the children list the walk already fetched -- no extra scans.
    -- Returns the 7-tile array AND the panel visibility ("open"/"closed") shared
    -- by the whole chain. Tiles keep their own Visible=true and nonzero
    -- AbsoluteSize even inside a closed panel (layout still resolves), so both
    -- states are structurally readable; the RESOLUTION decides how much closed
    -- evidence is trusted.
    local function sevenTileChildren(kids)
        local byClass = {}
        local byClassVis = {}
        for _, c in ipairs(kids) do
            local pv = c:IsA("GuiObject") and c.Visible and visible(c) or false
            if pv then
                local arr = byClass[c.ClassName]
                if not arr then
                    arr = {}
                    byClass[c.ClassName] = arr
                    byClassVis[c.ClassName] = pv
                end
                arr[#arr + 1] = c
            end
        end
        for cls, arr in pairs(byClass) do
            if #arr == 7 then
                local minA, maxA = math.huge, 0
                local uniform = true
                for _, c in ipairs(arr) do
                    local a = c.AbsoluteSize.X * c.AbsoluteSize.Y
                    if a <= 0 then
                        uniform = false
                        break
                    end
                    if a < minA then minA = a end
                    if a > maxA then maxA = a end
                end
                if uniform and maxA <= minA * 1.75 then    -- slot tiles are near-uniform
                    return arr, byClassVis[cls]
                end
            end
        end
        return nil
    end

    -- Stable visual order for the 7 slot tiles: LayoutOrder when genuinely
    -- informative (all values distinct), otherwise row-major screen position with
    -- a row tolerance of half a tile height, so a grid never mis-sorts rows over
    -- a few pixels and a horizontal strip naturally orders left-to-right.
    local function orderSlotTiles(arr)
        -- Snapshot sort inputs so moving UI cannot invalidate the comparator.
        local ordered = {}
        local lo, pos = {}, {}
        local totalH = 0
        for i, c in ipairs(arr) do
            ordered[i] = c
            lo[c] = c.LayoutOrder
            pos[c] = c.AbsolutePosition
            totalH = totalH + c.AbsoluteSize.Y
        end
        local seenLO, allDistinct = {}, true
        for _, c in ipairs(ordered) do
            if seenLO[lo[c]] then
                allDistinct = false
                break
            end
            seenLO[lo[c]] = true
        end
        if allDistinct then
            table.sort(ordered, function(a, b) return lo[a] < lo[b] end)
            return ordered
        end
        local rowTol = math.max(4, (totalH / #ordered) * 0.5)
        table.sort(ordered, function(a, b)
            local ay, by = pos[a].Y, pos[b].Y
            if math.abs(ay - by) > rowTol then return ay < by end
            return pos[a].X < pos[b].X
        end)
        return ordered
    end

    local found, seen, evidenceMap = {}, {}, {}
    local explicitUnavailableSlots = {}
    -- Deduplicate tiles by instance; visual position is the primary slot.
    local tileList = {}
    local tileByInst = {}
    -- Candidate 7-slot containers seen during the walk (first few only).
    local slotContainers = {}

    local function recordTile(tileInst, dayNum, src, flatLabel, vis)
        local rec = tileByInst[tileInst]
        if rec then
            if not rec.day and tonumber(dayNum) then rec.day = tonumber(dayNum) end
            -- An "open" sighting upgrades a tile first seen through a closed chain.
            if vis == "open" then rec.vis = "open" end
            return rec
        end
        -- Hard cap: each record costs a capped descendant scan; a UI that looks
        -- like dozens of tiles (inventory "Slot1..SlotN" inside a reward-named
        -- panel) must not turn the walk into a scan storm.
        if #tileList >= 14 then
            return nil
        end
        local claimM, checkM, buttonM, timerM
        if flatLabel then
            -- Flat layout: only the label's own marker/subtree is attributable.
            claimM, checkM, buttonM, timerM = tileMarkers(tileInst, 60)
            local selfKind = markerKind(flatLabel)
            claimM = claimM or selfKind == "claim"
            checkM = checkM or selfKind == "check"
        else
            claimM, checkM, buttonM, timerM = tileMarkers(tileInst, 120)
        end
        rec = {
            inst = tileInst,
            day = tonumber(dayNum),
            claim = claimM,
            check = checkM,
            btn = buttonM,
            timer = timerM,
            src = src,
            flat = flatLabel ~= nil,
            vis = vis or "open",
        }
        tileByInst[tileInst] = rec
        tileList[#tileList + 1] = rec
        return rec
    end

    -- Incremental discovery cap. GetChildren is expanded a small batch at a time;
    -- no full descendant table is ever allocated on one frame.
    local nodeBudget = 40000
    local sliceUnits = 0
    local function sliceStep(cost)
        sliceUnits = sliceUnits + (cost or 1)
        if sliceUnits >= 120 then
            sliceUnits = 0
            if perfSliceStarted then
                local sliceCpu = os.clock() - perfSliceStarted
                perfCpu = perfCpu + sliceCpu
                perfSliceMax = math.max(perfSliceMax, sliceCpu)
                perfSliceStarted = nil
            end
            task.wait()
            if Settings.perfDiag then perfSliceStarted = os.clock() end
        end
    end

    -- Once located, only the exact Daily panel is revisited. It is invalidated by
    -- its watcher when destroyed/replaced; there is no periodic full-tree sweep.
    local scanRoot, rootCtx = PlayerGui, 1
    local cachedRoot = State.dailyContRoot or Daily.resolveKnownPanelRoot()
    if cachedRoot then
        if cachedRoot.Parent and cachedRoot:IsDescendantOf(PlayerGui) then
            scanRoot, rootCtx = cachedRoot, 2
            if State.dailyWatchedRoot ~= cachedRoot then Daily.watchPanel(cachedRoot) end
        else
            State.dailyContRoot = nil
        end
    end
    local stack, stackCtx = {}, {}
    if scanRoot == PlayerGui then
        local roots = scanRoot:GetChildren()
        for i = #roots, 1, -1 do stack[#stack + 1], stackCtx[#stackCtx + 1] = roots[i], rootCtx end
    else
        stack[1], stackCtx[1] = scanRoot, rootCtx
    end
    local processed = 0
    local walkTruncated = false
    while #stack > 0 do
        if not Settings.dailyReward or State.closed then break end
        if processed >= nodeBudget then
            walkTruncated = true
            break
        end
        local inst = table.remove(stack)
        local pc = table.remove(stackCtx)
        local nm = inst.Name
        -- Disabled ScreenGuis remain readable as closed-panel evidence.
        if pc == nil or pc == 0
            or nm == GUI_NAME or nm == LEGACY_GUI_NAME then                   -- never scan our own GUI
            sliceStep(0.1)        -- skipped subtrees still pace the loop
        else
            processed = processed + 1
            sliceStep(1)

            local lowName = nm and nm:lower() or ""
            -- Reward context = any ancestor named like the Daily Prizes / login-reward UI.
            local nowDaily = pc == 2
                or lowName:find("daily", 1, true) ~= nil
                or lowName:find("login", 1, true) ~= nil
                or lowName:find("prize", 1, true) ~= nil
                or lowName:find("reward", 1, true) ~= nil
                or lowName:find("gift", 1, true) ~= nil
                or lowName:find("streak", 1, true) ~= nil
                or lowName:find("calendar", 1, true) ~= nil

            local recordedViaText = false
            if inst:IsA("TextLabel") or inst:IsA("TextButton") then
                local ok, txt = pcall(function() return inst.Text end)
                if ok and type(txt) == "string" and txt ~= "" then
                    local up = txt:upper()
                    local dayNum = up:match("DAY%s*(%d+)")
                    -- A label whose ENTIRE text is "Day N" is a day tile in its own
                    -- right, even with no daily-named ancestor: this game parents its
                    -- panels under generically-named ScreenGuis (ScreenGui/HudGui/
                    -- MergeGui), so the ancestor-name context can never be required.
                    -- Substring matches ("...day 3 left...") still need the context.
                    local pureDay = up:match("^%s*DAY%s*%d+%s*$") ~= nil
                    local pv = (dayNum and (nowDaily or pureDay)) and visible(inst) or false
                    if pv then
                        -- Only attribute parent/sibling markers when we have a real single-day
                        -- container. If the label's parent already holds 2+ day labels it is a
                        -- flat grid: shared markers are never attributed to one day; the flat
                        -- record below keeps only label-local evidence.
                        local tile = inst.Parent
                        if tile and dayLabelCount(tile, 2, 200) < 2 then
                            -- Stay within one tile; stop before the multi-tile grid.
                            for _ = 1, 3 do
                                local up2 = tile.Parent
                                if not up2 or up2 == PlayerGui or up2:IsA("ScreenGui") then break end
                                if dayLabelCount(up2, 2, 200) >= 2 then break end
                                tile = up2
                            end
                            recordTile(tile, dayNum, "text", nil, pv)
                            recordedViaText = true
                            sliceStep(300)   -- climb + marker scans charged to the slice
                        elseif tile then
                            recordTile(inst, dayNum, "text", inst, pv)
                            recordedViaText = true
                            sliceStep(150)
                        end
                    end
                end
            end

            -- Tile discovered by instance NAME ("Day1" / "Day_3" / "Slot2" /
            -- "Reward5" / "Prize4" / "Gift3"): covers UIs whose day number never
            -- appears as text. The number is metadata only; the visual slot model
            -- stays primary.
            if nowDaily and not recordedViaText and inst:IsA("GuiObject") then
                local nameNum = lowName:match("^day[%s_]*(%d+)$")
                    or lowName:match("^slot[%s_]*(%d+)$")
                    or lowName:match("^reward[%s_]*(%d+)$")
                    or lowName:match("^prize[%s_]*(%d+)$")
                    or lowName:match("^gift[%s_]*(%d+)$")
                -- Day-plausible numbers only, and tile-sized frames only: "Slot37" or
                -- a panel-sized "Reward1" are inventory/shop chrome, not day tiles.
                local n = tonumber(nameNum)
                local pv = (n and n >= 1 and n <= 31) and visible(inst) or false
                if pv
                    and inst.AbsoluteSize.X <= 300 and inst.AbsoluteSize.Y <= 300
                    and dayLabelCount(inst, 2, 200) < 2 then
                    recordTile(inst, n, "name", nil, pv)
                    sliceStep(300)
                end
            end

            -- Keep at most four daily-context seven-slot candidates.
            if nowDaily and #slotContainers < 4 then
                local okk, kids = pcall(function() return inst:GetChildren() end)
                local arr, cvis
                if okk and kids then arr, cvis = sevenTileChildren(kids) end
                if arr then
                    slotContainers[#slotContainers + 1] = { inst = inst, tiles = arr, vis = cvis }
                end
                sliceStep(10)
            end
            local childContext = nowDaily and 2 or 1
            local children = inst:GetChildren()
            for i = #children, 1, -1 do
                stack[#stack + 1] = children[i]
                stackCtx[#stackCtx + 1] = childContext
            end
        end
    end

    if not Settings.dailyReward or State.closed then
        if perfSliceStarted then
            local sliceCpu = os.clock() - perfSliceStarted
            perfCpu = perfCpu + sliceCpu
            perfSliceMax = math.max(perfSliceMax, sliceCpu)
        end
        if Settings.perfDiag then
            State.perfRecord("dailyGuiScan", perfSliceMax)
            State.perfRecord("dailyGuiScanTotal", perfCpu)
            State.perfScan("dailyGui", processed)
        end
        return
    end

    -- ===== SLOT RESOLUTION: the VISUAL slot position 1..7 is the primary =====
    -- ===== source; Day numbers are metadata; Daily.slot() is the fallback. ====
    -- Pick the 7-slot container: prefer one that actually contains a discovered
    -- day tile (an ON-SCREEN one over a closed one); a bare 7-tile container is
    -- trusted only when no day-labelled tile exists anywhere (label-less UI).
    local container = nil
    for _, wantOpen in ipairs({ true, false }) do
        for _, cand in ipairs(slotContainers) do
            if (cand.vis == "open") == wantOpen then
                for _, r in ipairs(tileList) do
                    if r.inst == cand.inst or r.inst:IsDescendantOf(cand.inst) then
                        container = cand
                        break
                    end
                end
            end
            if container then break end
        end
        if container then break end
    end
    -- The in-walk candidates are context-gated and can miss when the Daily panel
    -- sits under generically-named ancestors (pure "Day N" tiles): derive the
    -- container from the recorded tiles themselves -- 3+ tiles sharing one
    -- parent IS the slot row, if that parent passes the same 7-tile test.
    if not container and #tileList >= 3 then
        local parentCount = {}
        for _, r in ipairs(tileList) do
            local p = r.inst.Parent
            if p then
                parentCount[p] = (parentCount[p] or 0) + 1
            end
        end
        local best, bestN = nil, 0
        for p, n in pairs(parentCount) do
            if n > bestN then
                best, bestN = p, n
            end
        end
        if best and bestN >= 3 then
            local okk, kids = pcall(function() return best:GetChildren() end)
            local arr, cvis
            if okk and kids then arr, cvis = sevenTileChildren(kids) end
            if arr then
                container = { inst = best, tiles = arr, vis = cvis }
            end
        end
    end
    if not container and #tileList == 0 then
        container = slotContainers[1]
    end

    if container then
        State.dailyContRoot = container.inst    -- focused rescans target this subtree
        Daily.watchPanel(container.inst)
        -- POSITIONAL MODEL: slot N = N-th tile in stable visual order. The
        -- remote receives the visual position even when the label says "Day 14".
        -- OPEN panel: strong evidence (real claim button inside the single tile,
        -- no check marker) fires first -- multiple strong tiles all fire (gifts
        -- pile up over skipped days); with zero strong tiles, the claimed-prefix
        -- model, then EXACTLY ONE weak-marked tile.
        -- CLOSED panel: only the structural patterns a designer-default template
        -- cannot fake are trusted -- claimed prefix + next slot marked, a SINGLE
        -- strong button, or a SINGLE weak marker. The template state ("!" on all
        -- 7, or a claim button on every tile) stays blocked.
        local panelOpen = (container.vis or "open") == "open"
        local panelTag = panelOpen and "" or " panel=closed"
        local ordered = orderSlotTiles(container.tiles)
        local contPath = guiPath(container.inst) .. (panelOpen and "" or " panel=closed")
        local info = {}
        local dump = {}
        for i, child in ipairs(ordered) do
            local rec = nil
            for _, r in ipairs(tileList) do
                if r.inst == child or r.inst:IsDescendantOf(child) then
                    rec = r
                    break
                end
            end
            local claimM, checkM, buttonM, timerM, day, src
            if rec then
                claimM, checkM, buttonM, timerM, day, src =
                    rec.claim, rec.check, rec.btn, rec.timer, rec.day, rec.src
            else
                claimM, checkM, buttonM, timerM = tileMarkers(child, 120)
                src = "pos"
            end
            info[i] = { claim = claimM, check = checkM, btn = buttonM, timer = timerM,
                day = day, src = src or "pos" }
            if checkM or timerM then explicitUnavailableSlots[i] = true end
            -- Compact per-slot record: c=claim marker, k=check(claimed), b=real
            -- button, t=timer. Short keys keep all 7 slots inside one feed line.
            dump[#dump + 1] = string.format("s%d{d=%s c=%d k=%d b=%d t=%d %s}",
                i, tostring(day or "?"), claimM and 1 or 0, checkM and 1 or 0,
                buttonM and 1 or 0, timerM and 1 or 0, src or "pos")
        end

        local strong = {}
        for i, t in ipairs(info) do
            if t.btn and not t.check and not t.timer then
                strong[#strong + 1] = i
            end
        end
        -- Multi-strong is honored only with the panel ON SCREEN; a closed panel
        -- with 2+ buttoned tiles is indistinguishable from a button-on-every-tile
        -- template, so it falls through to the prefix/single-evidence rules.
        if #strong >= 1 and (panelOpen or #strong == 1) then
            for _, slot in ipairs(strong) do
                if not seen[slot] then
                    seen[slot] = true
                    found[#found + 1] = slot
                    evidenceMap[slot] = string.format(
                        "ui:DailyPrizes:claimbutton slot=%d day=%s src=%s%s",
                        slot, tostring(info[slot].day or "?"), info[slot].src, panelTag)
                end
            end
            if #strong >= 2 then
                -- Gifts pile up unclaimed over skipped days: several tiles each
                -- holding a REAL claim button are all genuinely claimable, and
                -- claimSweep fires every one of them, server-paced.
                Daily.stateDiag(diagLine("[DailyState] gui census cont=" .. contPath .. " "
                    .. table.concat(dump, " ") .. " -> multi-claimable"), "gui-census")
            end
        else
            local weakSlot, weakCount = nil, 0
            for i, t in ipairs(info) do
                if t.claim and not t.check and not t.timer then
                    weakCount = weakCount + 1
                    weakSlot = i
                end
            end
            -- CONTIGUOUS-PREFIX MODEL: a clean run of claimed checkmarks from
            -- slot 1 (the panel's own progress bookkeeping) followed by a slot
            -- carrying a claim marker and no check/timer IS today's slot. This
            -- breaks the 2-weak-marker tie observed in the field (slots 1..5
            -- k=1, "!" on today AND on a future tile) with panel structure:
            -- only the slot RIGHT AFTER the claimed prefix can be the current
            -- day. Checks with gaps, zero checks, or an unmarked next slot all
            -- fall through to the strict single-weak rule.
            local prefixLen, prefixClean = 0, true
            for i, t in ipairs(info) do
                if t.check then
                    if i ~= prefixLen + 1 then
                        prefixClean = false
                        break
                    end
                    prefixLen = i
                end
            end
            local nextSlot = info[prefixLen + 1]
            -- The marked "next" slot may carry the weak marker OR a real claim
            -- button: on a closed panel multi-strong falls through to here, and
            -- the claimed prefix is exactly the structure that disambiguates it.
            if prefixClean and prefixLen >= 1 and nextSlot
                and (nextSlot.claim or nextSlot.btn)
                and not nextSlot.check and not nextSlot.timer then
                local slot = prefixLen + 1
                seen[slot] = true
                found[1] = slot
                evidenceMap[slot] = string.format(
                    "ui:DailyPrizes:prefix slot=%d after=%d claimed day=%s src=%s%s",
                    slot, prefixLen, tostring(nextSlot.day or "?"), nextSlot.src, panelTag)
            elseif weakCount == 1 then
                seen[weakSlot] = true
                found[1] = weakSlot
                evidenceMap[weakSlot] = string.format(
                    "ui:DailyPrizes:marker slot=%d day=%s src=%s%s",
                    weakSlot, tostring(info[weakSlot].day or "?"), info[weakSlot].src, panelTag)
            elseif weakCount >= 2 then
                -- Weak markers ("!"/red dot) on 2+ tiles with no usable claimed
                -- prefix prove nothing: stay blocked, but dump the first weak
                -- tile's content -- the disambiguating structure lives in there.
                Daily.stateDiag(diagLine("[DailyState] gui census cont=" .. contPath .. " "
                    .. table.concat(dump, " ") .. " -> weak markers on 2+ tiles, blocked"), "gui-census")
                for i, t in ipairs(info) do
                    if t.claim and not t.check and not t.timer then
                        Daily.stateDiag(diagLine("[DailyState] tile detail s" .. i .. " "
                            .. tileContentDump(ordered[i])), "tile-detail")
                        break
                    end
                end
            else
                Daily.stateDiag(diagLine("[DailyState] gui census cont=" .. contPath .. " "
                    .. table.concat(dump, " ") .. " -> none claimable"), "gui-census")
                -- Content probe of one tile (capped): shows the panel's real
                -- structure in the diagnostics whenever the census blocks the
                -- claim. Prefer a fully-unclassified tile; with none (e.g. every
                -- tile read as check), dump slot 1 so the misread is visible too.
                local probe, probeIdx = nil, 1
                for i, t in ipairs(info) do
                    if not (t.btn or t.check or t.claim or t.timer) then
                        probe = ordered[i]
                        probeIdx = i
                        break
                    end
                end
                probe = probe or ordered[1]
                if probe then
                    Daily.stateDiag(diagLine("[DailyState] tile detail s" .. probeIdx .. " "
                        .. tileContentDump(probe)), "tile-detail")
                end
            end
        end
    else
        -- Without a seven-slot grid, fold explicit day numbers to slots 1..7.
        local tiles = {}                    -- per-slot census, first sighting wins
        local closedStrongSlot, closedStrongCount = nil, 0
        for _, r in ipairs(tileList) do
            local slot = r.day and Daily.slot(r.day) or nil
            if slot then
                if not tiles[slot] then tiles[slot] = r end
                if r.check or r.timer then explicitUnavailableSlots[slot] = true end
                -- Pass A (strong): only a real claim button inside THIS tile is
                -- proof; the shared exclamation marker alone never is. A ticking
                -- countdown in the tile means time-locked: never claimable.
                -- CLOSED-panel tiles are collected separately: a claim button on
                -- every tile can be a template default, so closed strong evidence
                -- fires only when EXACTLY ONE such tile exists.
                if r.btn and not r.check and not r.timer and not seen[slot] then
                    if (r.vis or "open") == "open" then
                        seen[slot] = true
                        found[#found + 1] = slot
                        evidenceMap[slot] = string.format(
                            "ui:DailyPrizes:claimbutton%s sourceDay=%d slot=%d src=%s",
                            r.flat and "-flat" or "", r.day, slot, r.src)
                    else
                        closedStrongCount = closedStrongCount + 1
                        closedStrongSlot = slot
                    end
                end
            end
        end
        if #found == 0 and closedStrongCount == 1 then
            local r = tiles[closedStrongSlot]
            seen[closedStrongSlot] = true
            found[1] = closedStrongSlot
            evidenceMap[closedStrongSlot] = string.format(
                "ui:DailyPrizes:claimbutton%s sourceDay=%d slot=%d src=%s panel=closed",
                r.flat and "-flat" or "", r.day, closedStrongSlot, r.src)
        end
        -- Pass B (weak marker fallback): ONLY when Pass A found zero strong
        -- claim-button tiles. If EXACTLY ONE non-claimed tile shows a claim
        -- marker, that single unambiguous candidate is claimable; zero or 2+
        -- candidates (the observed shared "!" on all tiles) stay blocked.
        if #found == 0 then
            local weakSlot = nil
            local weakCount = 0
            local dump = {}
            for slot = 1, 7 do
                local t = tiles[slot]
                if t then
                    dump[#dump + 1] = string.format("day%d{claim=%d check=%d btn=%d t=%d src=%s%s%s}",
                        t.day, t.claim and 1 or 0, t.check and 1 or 0, t.btn and 1 or 0,
                        t.timer and 1 or 0, t.src, t.flat and " flat" or "",
                        (t.vis or "open") == "open" and "" or " closed")
                    if t.claim and not t.check and not t.timer then
                        weakCount = weakCount + 1
                        weakSlot = slot
                    end
                end
            end
            if weakCount == 1 then
                seen[weakSlot] = true
                found[1] = weakSlot
                evidenceMap[weakSlot] = string.format(
                    "ui:DailyPrizes:marker sourceDay=%d slot=%d src=%s%s",
                    tiles[weakSlot].day, weakSlot, tiles[weakSlot].src,
                    (tiles[weakSlot].vis or "open") == "open" and "" or " panel=closed")
            elseif weakCount >= 2 then
                -- Visible on-change capped diagnostic via stateDiag.
                Daily.stateDiag(diagLine("[DailyState] gui tiles " .. table.concat(dump, " ")
                    .. " -> ambiguous, blocked"), "gui-census")
            elseif #dump > 0 then
                -- Fresh scan saw day tiles yet nothing claimable: per-tile census
                -- explains exactly what blocked the claim. Capped via stateDiag.
                Daily.stateDiag(diagLine("[DailyState] gui census " .. table.concat(dump, " ")
                    .. " -> none claimable"), "gui-census")
                -- Content probe of one tile (capped), same purpose as in the
                -- positional model above: prefer unclassified, else the first.
                local probe = nil
                for _, r in ipairs(tileList) do
                    if not (r.btn or r.check or r.claim or r.timer) then
                        probe = r
                        break
                    end
                end
                probe = probe or tileList[1]
                if probe then
                    Daily.stateDiag(diagLine("[DailyState] tile detail " .. tileContentDump(probe.inst)), "tile-detail")
                end
            else
                -- Fresh scan found no readable day tiles at all (panel never
                -- mounted this session / non-tiled UI): opening the Daily Prizes
                -- panel once mounts it and from then on even closed reads work.
                Daily.stateDiag("[DailyState] gui census empty (no day tiles -- open the Daily Prizes panel once)", "gui-census")
            end
        end
    end

    table.sort(found)
    State.dailyGuiIdx = found
    State.dailyGuiEv = evidenceMap
    if not walkTruncated and next(explicitUnavailableSlots) ~= nil then
        State.dailyGuiUnavailableSlots = explicitUnavailableSlots
        State.dailyGuiNegativeAt = tick()
    else
        State.dailyGuiUnavailableSlots = {}
        State.dailyGuiNegativeAt = nil
    end
    -- Idle-backoff bookkeeping for the FULL-tree walk: scans that keep seeing
    -- nothing stretch the re-arm (6 -> 20s); any sighting snaps it back.
    if #tileList > 0 or #slotContainers > 0 or State.dailyContRoot then
        State.dailyScanIdleStreak = 0
    else
        State.dailyScanIdleStreak = math.min((State.dailyScanIdleStreak or 0) + 1, 4)
    end
    if walkTruncated then
        Daily.stateDiag(string.format("[Daily] gui scan hit the %d-node cap; results may be partial",
            nodeBudget), "scan-cap")
    end
    -- With nothing claimable, name every 7-slot candidate the walk saw (paths):
    -- the COPY-pasted log then pins the real Daily panel without another loop.
    if #found == 0 and #slotContainers > 0 then
        local cl = {}
        for i, cand in ipairs(slotContainers) do
            cl[#cl + 1] = i .. "=" .. guiPath(cand.inst)
        end
        Daily.stateDiag(diagLine("[DailyState] gui containers " .. table.concat(cl, " ")), "gui-cont")
    end
    -- On-change scan heartbeat: every detection outcome (including failures)
    -- leaves a visible trace in the console, as requested.
    Daily.stateDiag(string.format("[Daily] gui scan done: tiles=%d containers=%d claimable=%d",
        #tileList, #slotContainers, #found), "scan")
    if perfSliceStarted then
        local sliceCpu = os.clock() - perfSliceStarted
        perfCpu = perfCpu + sliceCpu
        perfSliceMax = math.max(perfSliceMax, sliceCpu)
    end
    if Settings.perfDiag then
        State.perfRecord("dailyGuiScan", perfSliceMax)
        State.perfRecord("dailyGuiScanTotal", perfCpu)
        State.perfScan("dailyGui", processed)
    end
end

-- Find the actually-claimable daily reward index/indexes from REAL replicated state,
-- WITHOUT assuming a fresh-account sequence. Scans only daily/login/gift/reward nodes.
-- SLOT SEMANTICS: the Daily Prizes UI is a FIXED list of 7 reward slots and
-- ClaimDailyReward expects the visible SLOT position 1..7 -- never an absolute streak
-- day. Already-claimed slots are skipped, locked/future slots are skipped, and absolute
-- day values found in state (8, 11, ...) are folded onto their weekly slot position.
-- Returns: slot indexes 1..7 (sorted array), evidenceMap (slot -> reason string). When
-- nothing is clearly claimable the array is empty and the caller MUST NOT fire.
function Daily.findClaimableIndexes()
    local d = gameData()
    local native = Daily.nativeSnapshot(d)
    if native then
        Daily.syncNativeCycle(native)
        return native.slots, native.evidence
    end
    if type(d) ~= "table" then return {}, {} end

    -- Daily/login/gift/reward related nodes ONLY. No generic state scanning.
    local DAILY_KEYS = {
        "DailyReward", "DailyRewards", "DailyPrize", "DailyPrizes",
        "DailyLogin", "LoginReward", "LoginRewards",
        "DailyGift", "DailyGifts", "Daily", "Gifts", "Rewards",
        "Streak", "LoginStreak",
    }

    -- Fields whose truth means "already done / unavailable" -> hard skip.
    local HARD_SKIP = { "Claimed", "Collected", "Received", "Redeemed", "Taken",
        "Checkmarked", "Locked", "Disabled", "Expired" }
    -- Boolean availability fields that, when false, mean explicitly NOT claimable.
    local UNAVAILABLE = { "Available", "CanClaim", "Claimable", "Ready",
        "CanCollect", "CanReceive", "CanRedeem", "Unlocked" }
    -- Boolean availability fields that, when true, are positive claimable evidence.
    local POSITIVE = { "Claimable", "CanClaim", "Ready", "Available",
        "CanCollect", "CanReceive", "CanRedeem" }
    -- String status/name fields and the tokens that flip them positive / negative.
    local STRING_FIELDS = { "State", "Status", "Type", "Name" }
    local POSITIVE_TOKENS = { "claimable", "claim", "ready", "available",
        "collect", "receive", "redeem", "unlocked" }
    local NEGATIVE_TOKENS = { "claimed", "collected", "received", "redeemed",
        "taken", "locked", "expired", "disabled" }
    -- Fields that can name the entry's slot, in priority order. Streak-progress fields
    -- (LoginDay/StreakDay/CurrentDay...) are deliberately NOT here: they describe the
    -- account's absolute progress, not the slot index the remote expects.
    local INDEX_FIELDS = { "Slot", "Position", "Index", "Day", "RewardIndex", "GiftIndex", "Id" }
    -- Dynamic nodes and weak pointers still require positive proof.
    local POINTER_FIELDS = { "Current", "CurrentDay", "Next", "NextDay",
        "Available", "AvailableIndex", "ClaimableIndex", "CurrentReward",
        "CurrentGift", "Today", "TodayIndex" }
    local WEAK_POINTER = { Next = true, NextDay = true }

    -- One entry's claim state: returns true + evidence (claimable), false + reason
    -- (explicitly not claimable), or nil (no opinion).
    local function entryState(entry)
        if type(entry) ~= "table" then return nil, nil end

        -- Hard skips: already claimed / collected / locked / expired ...
        for _, k in ipairs(HARD_SKIP) do
            if caseValue(entry, k) == true then return false, k .. "=true" end
        end
        -- Explicit unavailable booleans.
        for _, k in ipairs(UNAVAILABLE) do
            if caseValue(entry, k) == false then return false, k .. "=false" end
        end
        for _, k in ipairs(STRING_FIELDS) do
            local v = caseValue(entry, k)
            if type(v) == "string" then
                local lv = v:lower()
                for _, tok in ipairs(NEGATIVE_TOKENS) do
                    if lv:find(tok, 1, true) then return false, k .. "=" .. v end
                end
            end
        end

        local ev = {}
        -- Positive boolean evidence.
        for _, k in ipairs(POSITIVE) do
            if caseValue(entry, k) == true then ev[#ev + 1] = k .. "=true" end
        end
        -- Unlocked=true counts only when not already claimed.
        if caseValue(entry, "Unlocked") == true and caseValue(entry, "Claimed") ~= true then
            ev[#ev + 1] = "Unlocked=true"
        end
        -- Positive status/name strings.
        for _, k in ipairs(STRING_FIELDS) do
            local v = caseValue(entry, k)
            if type(v) == "string" then
                local lv = v:lower()
                for _, tok in ipairs(POSITIVE_TOKENS) do
                    if lv:find(tok, 1, true) then ev[#ev + 1] = k .. "=" .. v break end
                end
            end
        end

        if #ev > 0 then
            if caseValue(entry, "Claimed") == false then ev[#ev + 1] = "Claimed=false" end
            return true, table.concat(ev, " ")
        end
        return nil, nil
    end

    -- Resolve an entry's SLOT index. The entry's numeric key in the node IS its position
    -- in the fixed 7-slot list, so a key already in 1..7 wins; explicit slot/index fields
    -- are only a fallback (their value is folded onto 1..7 by addIndex).
    local function entryIndex(entry, key)
        local kn = tonumber(key)
        if kn and kn >= 1 and kn <= 7 then return kn end
        for _, f in ipairs(INDEX_FIELDS) do
            local n = tonumber(caseValue(entry, f))
            if n then return n end
        end
        return kn
    end

    local found, seen, evidenceMap = {}, {}, {}
    -- ClaimDailyReward takes the visible SLOT position 1..7: every stored index goes
    -- through Daily.slot(), which folds absolute streak-day values (8, 11, ...) onto
    -- their weekly slot.
    local function addIndex(idx, evidence)
        local slot = Daily.slot(idx)
        if not slot then return end
        if not seen[slot] then
            seen[slot] = true
            found[#found + 1] = slot
            evidenceMap[slot] = evidence
        end
    end

    local nodeKeys = {}
    local seenNodeKey = {}
    for _, key in ipairs(DAILY_KEYS) do
        if not seenNodeKey[key:lower()] and type(caseValue(d, key)) == "table" then
            seenNodeKey[key:lower()] = true
            nodeKeys[#nodeKeys + 1] = key
        end
    end
    for k, v in pairs(d) do
        local ks = tostring(k)
        if type(v) == "table" and not seenNodeKey[ks:lower()] and Daily.stateKeyRelevant(ks) then
            seenNodeKey[ks:lower()] = true
            nodeKeys[#nodeKeys + 1] = ks
        end
    end

    for _, key in ipairs(nodeKeys) do
        local node = caseValue(d, key)
        if type(node) == "table" then
            -- Pointer fields designate which slot is current/available. We claim that slot
            -- ONLY when its entry (or the flat parent node) carries positive evidence, or
            -- is explicitly not-yet-claimed (Claimed=false) and not otherwise blocked.
            -- This never claims arbitrary other slots just because they exist. A pointer
            -- holding an absolute day (e.g. 11) is resolved via its folded slot position.
            for _, ptr in ipairs(POINTER_FIELDS) do
                local p = tonumber(caseValue(node, ptr))
                if p and p >= 1 then
                    local slotP = Daily.slot(p)
                    local entry = node[p]
                    if type(entry) ~= "table" then entry = caseValue(node, tostring(p)) end
                    if type(entry) ~= "table" and slotP ~= p then
                        entry = node[slotP]
                        if type(entry) ~= "table" then entry = caseValue(node, tostring(slotP)) end
                    end
                    local target = (type(entry) == "table") and entry or node
                    local source = (type(entry) == "table") and "pointer->entry" or "pointer->node"
                    local st, evstr = entryState(target)
                    if st == true then
                        addIndex(p, string.format("%s.%s=%d %s %s", key, ptr, p, source, evstr or ""))
                    elseif st == nil and not WEAK_POINTER[ptr] and caseValue(target, "Claimed") == false then
                        addIndex(p, string.format("%s.%s=%d %s Claimed=false", key, ptr, p, source))
                    end
                end
            end
            -- Per-entry scan: claim entries that carry explicit positive evidence. Without
            -- a pointer we require explicit evidence so we never guess which un-claimed day
            -- is "today" vs a future locked day.
            for ek, ev in pairs(node) do
                if type(ev) == "table" then
                    local st, evstr = entryState(ev)
                    if st == true then
                        local idx = entryIndex(ev, ek)
                        addIndex(idx, string.format("%s.%s %s", key, tostring(idx or ek), evstr or ""))
                    end
                end
            end
            -- Flat node that IS a single reward (no sub-entries): claim it if it carries
            -- explicit positive evidence and names its own day.
            local st, evstr = entryState(node)
            if st == true then
                local idx = entryIndex(node, nil)
                if idx then addIndex(idx, string.format("%s %s", key, evstr or "")) end
            end
        end
    end

    table.sort(found)
    if #found > 0 then
        return found, evidenceMap
    end

    -- State census (capped, on-change): nothing claimable came out of the daily
    -- nodes, so dump WHICH nodes exist and their first-level scalar fields. This
    -- makes the silent state path diagnosable without guessing. Ticking countdown
    -- fields are skipped so the on-change dedupe is not churned every second.
    -- Own 30s throttle + own dedupe key: claimSweep runs every loop tick, and
    -- alternating with the "[Daily] no claimable" line through stateDiag's
    -- shared last-text dedupe burned the diagnostic cap in seconds.
    if tick() - (State.dailyCensusAt or 0) >= 30 then
        State.dailyCensusAt = tick()
        local function tickingKey(k)
            local lk = tostring(k):lower()
            return lk:find("countdown", 1, true) or lk:find("timeleft", 1, true)
                or lk:find("remaining", 1, true) or lk:find("timer", 1, true)
                or lk:find("seconds", 1, true)
        end
        if not State.dailyKeysCensusDone then
            State.dailyKeysCensusDone = true
            local keys = {}
            for k, v in pairs(d) do
                keys[#keys + 1] = tostring(k) .. (type(v) == "table" and "*" or "")
            end
            table.sort(keys)
            local kline = "[DailyState] data keys: " .. table.concat(keys, " ")
            if #kline > 420 then kline = kline:sub(1, 417) .. "..." end
            Daily.stateDiag(kline, "data-keys")
        end
        local parts = {}
        for _, key in ipairs(nodeKeys) do
            if #parts >= 6 then break end
            local node = caseValue(d, key)
            if type(node) == "table" then
                local fields, n = {}, 0
                for k, v in pairs(node) do
                    if n > 5 then break end
                    local tv = type(v)
                    if tv == "table" then
                        n = n + 1
                        local inner, m = {}, 0
                        for ik, iv in pairs(v) do
                            if m >= 4 then break end
                            local itv = type(iv)
                            if itv == "table" then
                                m = m + 1
                                inner[#inner + 1] = tostring(ik) .. "{..}"
                            elseif not tickingKey(ik) then
                                m = m + 1
                                local sv = tostring(iv)
                                if #sv > 10 then sv = sv:sub(1, 10) end
                                inner[#inner + 1] = tostring(ik) .. "=" .. sv
                            end
                        end
                        fields[#fields + 1] = tostring(k) .. "{" .. table.concat(inner, " ") .. "}"
                    elseif (tv == "boolean" or tv == "number" or tv == "string") and not tickingKey(k) then
                        n = n + 1
                        local sv = tostring(v)
                        if #sv > 12 then sv = sv:sub(1, 12) end
                        fields[#fields + 1] = tostring(k) .. "=" .. sv
                    end
                end
                parts[#parts + 1] = key .. "{" .. table.concat(fields, " ") .. "}"
            end
        end
        local line
        if #parts > 0 then
            line = "[DailyState] state census " .. table.concat(parts, " ") .. " -> none claimable"
        else
            line = "[DailyState] state census: no daily keys in state"
        end
        if #line > 420 then line = line:sub(1, 417) .. "..." end
        Daily.stateDiag(line, "state-census")
    end

    -- If replica state is silent, use the read-only UI result.
    return Daily.findClaimableIndexesFromGui()
end

-- Claim only proven slots; one in-flight confirmation prevents duplicates.
-- Only unresolved, replica-proven gifts arm this one-shot timer. No idle poll.
function Daily.scheduleRetry(delay)
    if State.closed or not State.running or not Settings.dailyReward then return end
    local due = tick() + math.max(0.05, tonumber(delay) or 2)
    if State.dailyRetryTask and coroutine.status(State.dailyRetryTask) ~= "dead"
        and State.dailyRetryDue and State.dailyRetryDue <= due then return end
    State.cancelTaskField("dailyRetryTask")
    State.dailyRetryDue = due
    local generation = State.dailyWakeGeneration or 0
    State.dailyRetryTask = task.delay(math.max(0.05, due - tick()), function()
        State.dailyRetryTask, State.dailyRetryDue = nil, nil
        if generation ~= (State.dailyWakeGeneration or 0) then return end
        Daily.requestWake("unconfirmed-gift")
    end)
end

function Daily.claimSweep()
    if State.closed or not State.running or not Settings.dailyReward then return false end
    local remote = Daily.resolveRemote()
    if not remote then
        return false
    end

    if State.dailyBurstActive then
        return false
    end

    -- Detect the actually-claimable index(es) from real state. No guessing, no order
    -- assumptions, no fresh-account fallback.
    local claimable, evidenceMap = Daily.findClaimableIndexes()

    -- Nothing detectably claimable from state or GUI: fire NOTHING. The census
    -- diagnostics (state + gui + tile detail) already explain what was seen and
    -- why it did not qualify; a claim only ever happens against positive evidence.
    if #claimable == 0 then
        State.cancelTaskField("dailyRetryTask")
        State.dailyRetryDue = nil
        -- A completed targeted scan that sees no claimable tile is the real
        -- consumed/unavailable edge.  The next positive edge becomes a new
        -- generation even if its text/evidence is identical to yesterday's.
        local triedAny, allTriedUnavailable = false, true
        for slot in pairs(State.dailyTriedSlots or {}) do
            triedAny = true
            if not (State.dailyGuiUnavailableSlots and State.dailyGuiUnavailableSlots[slot]) then
                allTriedUnavailable = false
                break
            end
        end
        local explicitUnavailable = triedAny and allTriedUnavailable
            and State.dailyGuiNegativeAt ~= nil and State.dailyGuiScanAt ~= nil
            and not State.dailyGuiScanBusy
        if explicitUnavailable then
            State.dailyHadClaimable = false
            State.dailyPositiveIdentity = nil
        end
        -- Boot silence is not an unavailable edge until a scan publishes.
        if State.dailyGuiScanAt then
            Daily.stateDiag("[Daily] no claimable reward detected", "claim")
        end
        return false
    end

    -- Capture state before dispatch for confirmation.
    local beforeSig = Daily.stateSignature()
    local nativeBefore = Daily.nativeSnapshot(gameData())

    -- Anti-periodic-retry gate (state-based, NOT timed): if we already fired for this exact
    -- state AND detection and nothing changed, do not fire again. The key folds the state
    -- signature TOGETHER WITH the detected slot set: two different detections under one
    -- unchanged state signature are two different claims. Field bug this fixes: gift 6
    -- claimed+confirmed, then the freshly scanned slot-7 detection was eaten forever by
    -- "unchanged since last fire" because the key was the state signature alone.
    local slotIdentity = {}
    for _, idx in ipairs(claimable) do
        slotIdentity[#slotIdentity + 1] = tostring(idx)
    end
    -- Evidence strings can contain mutable UI text; never use them to re-arm a
    -- slot.  The stable identity is the daily replica signature plus the proven
    -- slot set.  A changed identity advances diagnostics/generation, but tried
    -- slots are cleared only after a completed no-claimable observation.
    local positiveIdentity = tostring(beforeSig or "noSig") .. "|slots=" .. table.concat(slotIdentity, ",")
    if not State.dailyHadClaimable then
        State.dailyAvailabilityGeneration = (State.dailyAvailabilityGeneration or 0) + 1
        State.dailyTriedSlots = {}
    elseif State.dailyPositiveIdentity ~= positiveIdentity then
        State.dailyAvailabilityGeneration = (State.dailyAvailabilityGeneration or 0) + 1
    end
    State.dailyPositiveIdentity = positiveIdentity
    State.dailyHadClaimable = true
    State.dailyTriedSlots = State.dailyTriedSlots or {}

    local toFire = {}
    local retryAt
    for _, idx in ipairs(claimable) do
        if nativeBefore then
            -- Dispatch is not collection. Old tried flags must never hide a
            -- gift whose authoritative Claimed flag is still false.
            local attempt = State.dailyClaimAttempts and State.dailyClaimAttempts[idx]
            if not attempt or tick() >= attempt.nextAt then
                toFire[1] = idx
                break -- one gift per confirmation window, never a native burst
            end
            retryAt = math.min(retryAt or math.huge, attempt.nextAt)
        elseif not State.dailyTriedSlots[idx] then
            toFire[#toFire + 1] = idx
        end
    end
    if nativeBefore then
        if #toFire > 0 then
            State.cancelTaskField("dailyRetryTask")
            State.dailyRetryDue = nil
        elseif retryAt then
            Daily.scheduleRetry(retryAt - tick())
        end
    end
    local generation = State.dailyAvailabilityGeneration or 1
    if #toFire == 0 then
        Daily.stateDiag("[DailyState] generation " .. tostring(generation)
            .. (nativeBefore and " awaiting unconfirmed-gift retry"
                or " already attempted; waiting for unavailable -> available"), "claim")
        return false
    end

    local isRemoteFunction = remote:IsA("RemoteFunction")
    local callType = isRemoteFunction and "InvokeServer" or "FireServer"

    -- Diagnostic: what we found and why (actual fields that drove the decision).
    do
        local parts = {}
        for _, idx in ipairs(claimable) do
            parts[#parts + 1] = string.format("slot=%d evidence=%s", idx, tostring(evidenceMap[idx] or "?"))
        end
        Daily.stateDiag("[DailyState] claimable " .. table.concat(parts, " | "), "fire")
    end

    local burstToken = {}
    local toggleGeneration = State.dailyToggleGeneration or 0
    State.dailyBurstToken = burstToken
    State.dailyBurstActive = true            -- guard duplicate fire while confirming

    task.spawn(function()
        local fired = {}
        local responseConfirmed = {}
        -- Protected: the confirmation defer below must be scheduled NO MATTER
        -- WHAT, or dailyBurstActive stays stuck true and Auto Daily goes silent
        -- for the session.
        pcall(function()
            for ci, index in ipairs(toFire) do
                if State.closed or not Settings.dailyReward
                    or toggleGeneration ~= (State.dailyToggleGeneration or 0) then break end
                -- HARD GUARD (absolute invariant): the remote only ever receives a slot
                -- 1..7. Anything else is a detection bug -> blocked and logged, not fired.
                local slot = Daily.slot(index)
                if not slot or slot < 1 or slot > 7 then
                    Daily.stateDiag("[DailyState] blocked invalid idx=" .. tostring(index), "fire")
                else
                    local fresh = Daily.nativeSnapshot(gameData())
                    if nativeBefore and (not fresh or fresh.position ~= nativeBefore.position
                        or fresh.claimed[slot] or fresh.position + slot - 1 > fresh.streak) then
                        -- A page rollover or manual claim invalidates the old
                        -- multi-slot plan. Rebuild after confirmation instead.
                        break
                    end
                    State.dailyTriedSlots[slot] = true
                    if nativeBefore then
                        State.dailyClaimAttempts = State.dailyClaimAttempts or {}
                        local attempt = State.dailyClaimAttempts[slot] or {count=0}
                        attempt.count = math.min(attempt.count + 1, 6)
                        attempt.nextAt = tick() + math.min(60, 2 ^ attempt.count)
                        State.dailyClaimAttempts[slot] = attempt
                    end
                    local ok, err
                    State.perfRemote("Daily")
                    if isRemoteFunction then
                        ok, err = pcall(function() return remote:InvokeServer(slot) end)
                    else
                        ok, err = pcall(function() remote:FireServer(slot) end)
                    end
                    local responsePositive, responseNegative = false, false
                    if isRemoteFunction then
                        responseNegative = err == false
                        responsePositive = err == true
                        if type(err) == "table" then
                            for _, key in ipairs({ "Success", "Ok", "Claimed", "Collected", "Received" }) do
                                local outcome = caseValue(err, key)
                                if outcome == false then responseNegative = true end
                                if outcome == true then responsePositive = true end
                            end
                        end
                    end
                    if ok and not responseNegative then
                        fired[#fired + 1] = slot
                        -- FireServer pcall success proves only local dispatch.
                        -- InvokeServer confirms immediately only with an explicit
                        -- positive response; every other attempt waits for the
                        -- replicated daily signature to change below.
                        if isRemoteFunction and responsePositive then
                            responseConfirmed[slot] = true
                        end
                    end
                    -- Inter-claim pacing for a multi-gift pass only: never two
                    -- daily remotes inside the same frame burst.
                    if ci < #toFire then
                        task.wait(0.25)
                    end
                end
            end
        end)
        if #fired > 0 then
            Daily.stateDiag(string.format("[DailyState] fired slots=%s remote=%s call=%s",
                table.concat(fired, ","), tostring(remote.Name), callType), "fire")
        end

        -- One confirmation window per native gift. Re-read all remaining gifts
        -- afterwards; unresolved native slots back off independently (2..60s).
        -- The fallback GUI-only path keeps its conservative one-attempt guard.
        task.delay(0.75, function()
            if State.dailyBurstToken == burstToken then
                State.dailyBurstToken = nil
                State.dailyBurstActive = false
            end
            -- Whatever happened, the visible Daily Prizes UI now differs from the
            -- cached scan: drop BOTH the rescan timer and the published detection.
            -- Keeping the stale slots made the loop re-fire the just-claimed slot
            -- from cache (field log: second slots=6 fire, rejected) -- the next
            -- claim now waits for a FRESH scan of the updated panel instead.
            State.dailyGuiScanAt = nil
            State.dailyGuiIdx = {}
            State.dailyGuiEv = {}
            State.dailyGuiUnavailableSlots = {}
            State.dailyGuiNegativeAt = nil
            if State.closed or not State.running or not Settings.dailyReward then return end
            if toggleGeneration ~= (State.dailyToggleGeneration or 0) then
                Daily.requestWake("generation-changed")
                return
            end
            -- Drain the next ready gift, or arm one sparse retry for a still
            -- unclaimed native slot. A local send never permanently consumes it.
            Daily.requestWake("confirmation")
            local nativeAfter = Daily.nativeSnapshot(gameData())
            local slotText = #fired > 0 and table.concat(fired, ",") or "none"
            local afterSig = Daily.stateSignature()
            if #fired == 0 then
                return
            end
            local stateChanged = beforeSig ~= nil and afterSig ~= nil and afterSig ~= beforeSig
            local confirmedSlots, unconfirmedDispatches = {}, {}
            for _, slot in ipairs(fired) do
                if responseConfirmed[slot] or (nativeBefore and nativeAfter
                    and nativeAfter.position == nativeBefore.position
                    and not nativeBefore.claimed[slot] and nativeAfter.claimed[slot]) then
                    confirmedSlots[#confirmedSlots + 1] = slot
                else
                    unconfirmedDispatches[#unconfirmedDispatches + 1] = slot
                end
            end
            -- One global daily signature mutation proves that at least one
            -- RemoteEvent dispatch landed, not that every slot in a multi-gift
            -- burst did.  Count at most one otherwise-unconfirmed slot.
            if not nativeBefore and stateChanged and #unconfirmedDispatches > 0 then
                confirmedSlots[#confirmedSlots + 1] = unconfirmedDispatches[1]
            end
            if #confirmedSlots > 0 then
                UI.bumpActionCounter("daily", #confirmedSlots)
                Daily.stateDiag(string.format("[DailyState] confirmed slot=%s proof=%s",
                    table.concat(confirmedSlots, ","), stateChanged and "state-changed" or "server-response"), "confirm")
            elseif beforeSig == nil or afterSig == nil then
                -- Cannot compare signatures; record the attempt and do not retry.
                Daily.stateDiag(string.format("[DailyState] not confirmed slot=%s state unchanged (signature unavailable)", slotText), "confirm")
            else
                -- Native unconfirmed gifts remain eligible with bounded-frequency
                -- backoff; GUI-only evidence retains its conservative retry gate.
                Daily.stateDiag(string.format("[DailyState] not confirmed slot=%s state unchanged", slotText), "confirm")
            end
        end)
    end)

    return true
end

State.spinKeyLike = function(key)
    local low = tostring(key or ""):lower()
    return low:find("spin", 1, true) or low:find("wheel", 1, true)
end

State.spinNodeShape = function(node)
    if type(node) ~= "table" then return "nil" end
    local parts = {}
    for _, key in ipairs({ "CanSpin", "Ready", "Claimable", "Available", "FreeSpins", "Spins", "LastSpin",
        "Claimed", "Used", "Cooldown", "Countdown", "ResetAt", "NextAt", "NextAvailableAt" }) do
        if caseValue(node, key) ~= nil then parts[#parts + 1] = key end
    end
    return table.concat(parts, ",")
end

State.spinFindNode = function(data)
    if type(data) ~= "table" then return nil end
    local cached = State.spinNodeCache
    local cachedOwnerAttached = cached and (cached.owner == data
        or (cached.ownerRootKey ~= nil and data[cached.ownerRootKey] == cached.owner))
    if cached and cached.root == data and cachedOwnerAttached
        and cached.owner and cached.owner[cached.key] == cached.node
        and cached.shape == State.spinNodeShape(cached.node) then return cached.node, cached.path end
    local best, bestScore
    local function consider(owner, key, node, path, ownerRootKey)
        if type(node) ~= "table" then return end
        local leaf = tostring(path):match("[^%.]+$"):lower()
        if leaf:find("config", 1, true) or leaf:find("stats", 1, true)
            or leaf:find("progress", 1, true) or leaf:find("history", 1, true)
            or leaf:find("template", 1, true) then return end
        local nameLinked = State.spinKeyLike(path) and true or false
        local hasSpinField = caseValue(node, "CanSpin") ~= nil or caseValue(node, "FreeSpins") ~= nil
            or caseValue(node, "Spins") ~= nil or caseValue(node, "SpinId") ~= nil
            or caseValue(node, "LastSpin") ~= nil
        if not (nameLinked or hasSpinField) then return end
        local score = nameLinked and 10 or 0
        for _, field in ipairs({ "CanSpin", "Ready", "Claimable", "Available" }) do
            if caseValue(node, field) ~= nil then score = score + 18 end
        end
        for _, field in ipairs({ "FreeSpins", "Spins", "Claimed", "Used", "Cooldown", "Countdown",
            "CooldownRemaining", "TimeLeft", "ResetAt", "NextAt", "NextAvailableAt", "LastSpin" }) do
            if caseValue(node, field) ~= nil then score = score + 10 end
        end
        local correlated = nameLinked or caseValue(node, "CanSpin") ~= nil
            or caseValue(node, "FreeSpins") ~= nil or caseValue(node, "SpinId") ~= nil
            or caseValue(node, "LastSpin") ~= nil
        if correlated and score >= 18 and (not bestScore or score > bestScore
            or (score == bestScore and tostring(path) < tostring(best.path))) then
            best, bestScore = { root = data, owner = owner, ownerRootKey = ownerRootKey,
                key = key, node = node, path = path }, score
        end
    end
    for key, value in pairs(data) do
        consider(data, key, value, tostring(key), nil)
        local low = tostring(key):lower()
        if type(value) == "table" and (low:find("reward", 1, true) or low:find("event", 1, true)
            or low:find("daily", 1, true) or low:find("activity", 1, true)
            or low:find("minigame", 1, true)) then
            local visited = 0
            for childKey, child in pairs(value) do
                visited = visited + 1
                if visited > 100 then break end
                consider(value, childKey, child, tostring(key) .. "." .. tostring(childKey), key)
            end
        end
    end
    if best then
        best.shape = State.spinNodeShape(best.node)
        State.spinNodeCache = best
        return best.node, best.path
    end
    State.spinNodeCache = nil
    return nil
end

State.resolveSpinRemote = function()
    local folder = Services.ReplicatedStorage:FindFirstChild("Events")
    local remote = folder and folder:FindFirstChild("ClaimSpin")
    if not Daily.isRemote(remote) then return nil end
    Data.Events.ClaimSpin = remote
    local okPath, path = pcall(function() return remote:GetFullName() end)
    return { instance = remote, path = okPath and path or remote.Name,
        class = remote.ClassName, mode = remote:IsA("RemoteFunction") and "InvokeServer" or "FireServer" }
end

State.cancelSpinClockWake = function()
    State.spinClockToken = (State.spinClockToken or 0) + 1
    State.spinClockDue = nil
    if State.spinClockTask then
        pcall(task.cancel, State.spinClockTask)
        State.spinClockTask = nil
    end
end

State.scheduleSpinClockWake = function(seconds, source)
    seconds = tonumber(seconds)
    if not (seconds and seconds > 0 and Settings.spinReward and not State.closed) then return end
    local now = tick()
    local due = now + seconds
    local previousDue = State.spinClockDue
    -- Keep an already-armed earlier wake; later/conflicting UI evidence must not
    -- postpone a valid replica-derived deadline. Replace only with an earlier one.
    if previousDue and previousDue > now and previousDue <= due
        and State.spinClockTask and coroutine.status(State.spinClockTask) ~= "dead" then return end
    if State.spinClockTask then
        pcall(task.cancel, State.spinClockTask)
        State.spinClockTask = nil
    end
    State.spinClockToken = (State.spinClockToken or 0) + 1
    local token = State.spinClockToken
    State.spinClockDue = due
    State.spinClockTask = task.delay(seconds + 0.015, function()
        if token ~= State.spinClockToken or State.closed or not Settings.spinReward then return end
        State.spinClockTask = nil
        State.spinClockDue = nil
        State.requestSpinWake("clock:" .. tostring(source or "state"))
    end)
end

State.armSpinPendingTimeout = function(pending)
    if not pending then return end
    pending.timeoutToken = (pending.timeoutToken or 0) + 1
    local token = pending.timeoutToken
    State.cancelTaskField("spinPendingTask")
    State.spinPendingTask = task.delay(5.0, function()
        State.spinPendingTask = nil
        if State.closed or not State.running or not Settings.spinReward
            or State.spinPending ~= pending or pending.timeoutToken ~= token
            or (State.spinToggleGeneration or 0) ~= (pending.toggleGeneration or 0) then
            return
        end
        State.requestSpinWake("claim-confirmation-timeout")
    end)
end

State.spinNativeGroupEligible = function()
    local rewardInfo = Data.RewardInfo
    local groupId = type(rewardInfo) == "table" and tonumber(caseValue(rewardInfo, "GroupId")) or nil
    if not groupId or groupId <= 0 then return true, "no-group-requirement" end
    if State.spinGroupId == groupId and type(State.spinGroupEligible) == "boolean"
        and State.spinGroupCheckedAt and tick() - State.spinGroupCheckedAt < 60 then
        return State.spinGroupEligible, "cached-group-membership"
    end
    local ok, eligible = pcall(function() return player and player:IsInGroup(groupId) end)
    if not ok or type(eligible) ~= "boolean" then return nil, "group-membership-unavailable" end
    State.spinGroupId, State.spinGroupEligible = groupId, eligible
    State.spinGroupCheckedAt = tick()
    return eligible, "group-membership"
end

State.spinAvailability = function()
    State.spinCurrentPositiveIdentity = nil
    State.spinObservedLastSpin = nil
    local node, path = State.spinFindNode(gameData())
    if type(node) == "table" then
        local parts = { "replica", tostring(path) }
        local identityParts = { "replica", tostring(path) }
        -- Exact native controller proof observed in ClientGui.Rewards: the spin
        -- is available iff the group gate passes and SpinInterval has elapsed
        -- since Data.Rewards.Spin.LastSpin.
        local lastSpin = tonumber(caseValue(node, "LastSpin"))
        State.spinObservedLastSpin = lastSpin
        local spinInterval = type(Data.RewardInfo) == "table"
            and tonumber(caseValue(Data.RewardInfo, "SpinInterval")) or nil
        if lastSpin and spinInterval and spinInterval > 0 then
            local nextAt = lastSpin + spinInterval
            local remaining = nextAt - (DateTime.now().UnixTimestampMillis / 1000)
            local identity = table.concat({ "native", tostring(path), "next=" .. tostring(nextAt) }, "|")
            local nativeSignature = identity .. "|phase=" .. (remaining > 0 and "cooldown" or "ready")
            local eligible, eligibilityReason = State.spinNativeGroupEligible()
            if eligible ~= true then
                -- No membership-change signal exists here. A single sparse wake
                -- avoids caching a temporary group lock for the whole session.
                State.scheduleSpinClockWake(60, "group-recheck")
                return eligible, eligible == false and (tostring(path) .. ".group-locked")
                    or eligibilityReason, nativeSignature
            end
            if remaining > 0 then
                State.scheduleSpinClockWake(remaining, tostring(path) .. ".LastSpin")
                return false, tostring(path) .. ".native-cooldown", nativeSignature
            end
            State.spinCurrentPositiveIdentity = identity
            return true, tostring(path) .. ".native-ready", nativeSignature
        end
        for _, key in ipairs({ "CanSpin", "Ready", "Claimable", "Available", "Claimed", "Used",
            "Locked", "Disabled", "Unavailable" }) do
            parts[#parts + 1] = key .. "=" .. tostring(caseValue(node, key))
        end
        local spins = tonumber(caseValue(node, "FreeSpins") or caseValue(node, "Spins"))
        parts[#parts + 1] = "FreeSpins=" .. tostring(spins)
        identityParts[#identityParts + 1] = "FreeSpins=" .. tostring(spins)
        for _, key in ipairs({ "Generation", "CycleId", "SpinId", "ResetId", "RoundId", "ResetAt", "NextAt",
            "NextAvailableAt" }) do
            local value = caseValue(node, key)
            if value ~= nil then parts[#parts + 1] = key .. "=" .. tostring(value) end
        end
        for _, key in ipairs({ "Generation", "CycleId", "SpinId", "ResetId", "RoundId" }) do
            local value = caseValue(node, key)
            if value ~= nil then identityParts[#identityParts + 1] = key .. "=" .. tostring(value) end
        end
        for _, key in ipairs({ "ResetAt", "NextAt", "NextAvailableAt" }) do
            local _, kind, generation = State.timeEvidence(caseValue(node, key))
            if kind == "epoch" and generation then
                identityParts[#identityParts + 1] = key .. "=" .. tostring(generation)
            end
        end
        local stableIdentity = table.concat(identityParts, "|")
        local cooldownPhase = "unknown"
        local cooldownRemaining
        local cooldownEvidence = false
        for _, key in ipairs({ "Cooldown", "Countdown", "CooldownRemaining", "TimeLeft", "ResetAt", "NextAt",
            "NextAvailableAt" }) do
            local value = caseValue(node, key)
            if value ~= nil then
                cooldownEvidence = true
                local remaining = State.timeEvidence(value)
                if value == true then cooldownPhase = "cooldown"; break end
                if remaining ~= nil then
                    cooldownRemaining = remaining
                    cooldownPhase = remaining > 0 and "cooldown" or "ready"
                    break
                end
            end
        end
        parts[#parts + 1] = "phase=" .. cooldownPhase
        local signature = table.concat(parts, "|")
        if cooldownRemaining and cooldownRemaining > 0 then
            State.scheduleSpinClockWake(cooldownRemaining, tostring(path) .. ".cooldown")
        end

        if caseValue(node, "Claimed") == true or caseValue(node, "Used") == true then
            return false, tostring(path) .. ".claimed", signature
        end
        for _, key in ipairs({ "Locked", "Disabled", "Unavailable" }) do
            if caseValue(node, key) == true then return false, tostring(path) .. "." .. key, signature end
        end
        for _, key in ipairs({ "CanSpin", "Ready", "Claimable", "Available" }) do
            if caseValue(node, key) == false then
                return false, tostring(path) .. "." .. key .. "=false", signature
            end
        end
        if spins ~= nil and spins <= 0 then return false, tostring(path) .. ".no-free-spins", signature end
        for _, key in ipairs({ "Cooldown", "Countdown", "CooldownRemaining", "TimeLeft", "ResetAt", "NextAt",
            "NextAvailableAt" }) do
            local value = caseValue(node, key)
            if value ~= nil then
                local remaining = State.timeEvidence(value)
                if remaining and remaining > 0 then
                    State.scheduleSpinClockWake(remaining, tostring(path) .. "." .. key)
                    return false, tostring(path) .. "." .. key, signature
                end
            end
        end
        for _, key in ipairs({ "CanSpin", "Ready", "Claimable", "Available" }) do
            if caseValue(node, key) == true then
                State.spinCurrentPositiveIdentity = stableIdentity
                return true, tostring(path) .. "." .. key, signature
            end
        end
        if spins and spins > 0 then
            State.spinCurrentPositiveIdentity = stableIdentity
            return true, tostring(path) .. ".free-spins", signature
        end
        if cooldownEvidence and cooldownPhase == "ready" then
            State.spinCurrentPositiveIdentity = stableIdentity
            return true, tostring(path) .. ".cooldown-elapsed", signature
        end
    end
    local uiReady, uiReason, button = State.rewardUiAvailable("spin")
    if uiReady ~= nil then
        local buttonText = ""
        pcall(function() buttonText = tostring(button.Text or "") end)
        -- A stable UI path re-arms only after an unavailable edge.
        local identity = "ui:unknown"
        pcall(function() identity = "ui:" .. button:GetFullName() end)
        local signature = table.concat({ identity, buttonText, tostring(button and button.Visible),
            tostring(button and button.Active), tostring(State.spinUiEpoch or 0) }, "|")
        if uiReady then State.spinCurrentPositiveIdentity = identity end
        return uiReady, uiReason, signature
    end
    return nil, "no-replicated-or-ui-proof", "unknown"
end

UI.spinDiag = function(message, level)
    if message == UI.spinDiagLast or (UI.spinDiagCount or 0) >= 12 then return end
    UI.spinDiagLast, UI.spinDiagCount = message, (UI.spinDiagCount or 0) + 1
    UI.log(message, "Spin", level or "DEBUG")
end

State.clearSpinUiWatch = function()
    for _, conn in ipairs(State.spinUiConnections or {}) do
        UI.removeTrackedConnection(conn)
        pcall(function() conn:Disconnect() end)
    end
    State.spinUiConnections = nil
    State.spinUiWatchRoot = nil
end

State.requestSpinWake = function(reason, invalidateUi)
    if State.closed or not State.running or not Settings.spinReward then return false end
    if invalidateUi and State.invalidateFeatureUiCache then
        State.invalidateFeatureUiCache("spin")
        State.spinUiWatchDirty = true
    end
    if State.spinWakeQueued then
        State.spinWakeAgain = true
        return true
    end
    State.spinWakeQueued = true
    task.defer(function()
        if not State.closed and State.running and Settings.spinReward and processSpinReward then
            State.perfCall("spin", processSpinReward)
        end
        local rebuildWatch = State.spinUiWatchDirty == true
        State.spinUiWatchDirty = false
        State.spinWakeQueued = false
        if not State.closed and Settings.spinReward and State.ensureSpinUiWatch then
            State.ensureSpinUiWatch(rebuildWatch)
        end
        if State.spinWakeAgain then
            State.spinWakeAgain = false
            State.requestSpinWake("coalesced")
        end
    end)
    return true
end

State.ensureSpinUiWatch = function(force)
    if State.closed or not Settings.spinReward or not PlayerGui then
        State.clearSpinUiWatch()
        return
    end
    local nativeNode = State.spinFindNode(gameData())
    if type(nativeNode) == "table" and tonumber(caseValue(nativeNode, "LastSpin"))
        and type(Data.RewardInfo) == "table"
        and (tonumber(caseValue(Data.RewardInfo, "SpinInterval")) or 0) > 0 then
        State.clearSpinUiWatch()
        return
    end
    local cache = getFeatureUiCache and getFeatureUiCache("spin", force == true) or nil
    local root = cache and cache.root or nil
    if not force and root and State.spinUiWatchRoot == root and State.spinUiConnections then return end
    State.clearSpinUiWatch()
    State.spinUiWatchRoot = root
    State.spinUiConnections = {}
    local function watch(signal, callback)
        local conn = UI.trackConnection(signal:Connect(callback))
        State.spinUiConnections[#State.spinUiConnections + 1] = conn
    end
    local function changed(rebuild)
        State.spinUiEvidenceEpoch = (State.spinUiEvidenceEpoch or 0) + 1
        if rebuild then State.spinUiEpoch = (State.spinUiEpoch or 0) + 1 end
        State.requestSpinWake("ui-change", rebuild)
    end
    if root and root.Parent then
        local nativeRoot = root.Name == "Spin" and root.Parent.Name == "Content"
            and root.Parent.Parent and root.Parent.Parent.Name == "Rewards"
        if root:IsA("ScreenGui") then
            watch(root:GetPropertyChangedSignal("Enabled"), changed)
        elseif root:IsA("GuiObject") then
            watch(root:GetPropertyChangedSignal("Visible"), changed)
        end
        local ancestor, depth = root.Parent, 0
        while ancestor and ancestor ~= PlayerGui and depth < 8 do
            depth = depth + 1
            if ancestor:IsA("ScreenGui") then
                watch(ancestor:GetPropertyChangedSignal("Enabled"), changed)
                break
            elseif ancestor:IsA("GuiObject") then
                watch(ancestor:GetPropertyChangedSignal("Visible"), changed)
            end
            ancestor = ancestor.Parent
        end
        watch(root.DescendantAdded, function(obj)
            if obj:IsA("GuiButton") or obj:IsA("TextLabel") then changed(true) end
        end)
        watch(root.DescendantRemoving, function(obj)
            if obj:IsA("GuiButton") or obj:IsA("TextLabel") then changed(true) end
        end)
        watch(root.AncestryChanged, function(_, parent)
            if not parent then changed(true) end
        end)
        local actionButton
        for _, button in ipairs(cache.buttons or {}) do
            if button and button.Parent then
                local evidence = State.spinButtonEvidence(button)
                if evidence ~= "UNKNOWN" then actionButton = button; break end
            end
        end
        if actionButton then
            if actionButton:IsA("TextButton") then
                watch(actionButton:GetPropertyChangedSignal("Text"), changed)
            end
            watch(actionButton:GetPropertyChangedSignal("Visible"), changed)
            watch(actionButton:GetPropertyChangedSignal("Active"), changed)
            watch(actionButton.AncestryChanged, function(_, parent) if not parent then changed(true) end end)
        end
        if nativeRoot then
            for _, name in ipairs({ "Locked", "NextSpin" }) do
                local indicator = root:FindFirstChild(name)
                if indicator and indicator:IsA("GuiObject") then
                    watch(indicator:GetPropertyChangedSignal("Visible"), changed)
                end
            end
        end
        local labelCount = 0
        for _, label in ipairs(cache.labels or {}) do
            if labelCount >= 8 then break end
            if label and label.Parent and label:IsA("TextLabel") then
                local key = (tostring(label.Name) .. " " .. tostring(label.Parent.Name)):upper()
                local relevant = nativeRoot and label.Name == "Time"
                    or (not nativeRoot and (key:find("SPIN", 1, true) or key:find("NEXT", 1, true)
                        or key:find("TIME", 1, true) or key:find("COOLDOWN", 1, true)))
                if relevant then
                    labelCount = labelCount + 1
                    watch(label:GetPropertyChangedSignal("Text"), changed)
                    if not nativeRoot then watch(label:GetPropertyChangedSignal("Visible"), changed) end
                end
            end
        end
    else
        watch(PlayerGui.DescendantAdded, function(obj)
            if not (obj:IsA("GuiButton") or obj:IsA("TextLabel")) then return end
            local evidence = tostring(obj.Name or ""):upper()
            if obj:IsA("TextButton") or obj:IsA("TextLabel") then
                evidence = evidence .. " " .. tostring(obj.Text or ""):upper()
            end
            if evidence:find("SPIN", 1, true) or evidence:find("WHEEL", 1, true) then changed(true) end
        end)
    end
end

processSpinReward = function()
    if State.closed or not State.running or State.spinBusy or not Settings.spinReward then return false end
    local available, reason, signature = State.spinAvailability()
    signature = tostring(signature or "unknown")
    local currentIdentity = State.spinCurrentPositiveIdentity
    if available == true and State.spinClockDue
        and not (State.spinPending and State.spinPending.recoverAt) then
        State.cancelSpinClockWake()
    end

    -- Dispatch is not success.  A spin becomes consumed only after a relevant
    -- server signal, replica/UI state mutation, animation transition, or an
    -- explicit unavailable state is observed after the request.
    local pending = State.spinPending
    if pending then
        pending.toggleGeneration = State.spinToggleGeneration or 0
        local confirmedBy
        local observedLastSpin = State.spinObservedLastSpin
        if pending.beforeLastSpin ~= nil and observedLastSpin ~= nil
            and observedLastSpin ~= pending.beforeLastSpin then
            confirmedBy = "replica:Rewards.Spin.LastSpin-changed"
        elseif (State.spinSignalEpoch or 0) > (pending.signalEpoch or 0) then
            confirmedBy = "server-signal"
        elseif pending.beforeLastSpin == nil and available == false
            and (tostring(reason):find("^ui%.") == nil
                or reason == "ui.claimed" or reason == "ui.cooldown") then
            confirmedBy = "unavailable:" .. tostring(reason)
        elseif available == true and currentIdentity ~= nil
            and tostring(currentIdentity) ~= tostring(pending.identity) then
            confirmedBy = "cycle-identity-change"
        end
        if not confirmedBy then
            if tick() - (pending.pendingSince or tick()) < 5.0 then
                if not State.spinPendingTask then State.armSpinPendingTimeout(pending) end
                return false
            end
            if (pending.attempts or 1) >= 3 then
                pending.recoverAt = nil
                pending.recoveryExhausted = true
                State.cancelSpinClockWake()
                return false
            end
            if not pending.recoverAt then
                pending.recoverAt = tick() + 30 * 2 ^ ((pending.attempts or 1) - 1)
            end
            if tick() < pending.recoverAt then
                State.scheduleSpinClockWake(pending.recoverAt - tick(), "confirmation-recovery")
                return false
            end
            -- Re-read was performed above. Only authoritative native READY for
            -- this exact LastSpin authorizes recovery; UI churn never does.
            local remote = State.resolveSpinRemote()
            if available ~= true or pending.beforeLastSpin == nil
                or observedLastSpin ~= pending.beforeLastSpin or not remote
                or tostring(currentIdentity) ~= tostring(pending.identity) then
                pending.recoverAt = nil
                return false
            end
            pending.recoverAt = nil
            State.cancelSpinClockWake()
            pending.attempts = (pending.attempts or 1) + 1
            pending.pendingSince = tick()
            State.spinBusy = true
            local attempted, dispatched, detail = State.callResolvedRemote(remote, "Spin")
            State.spinBusy = false
            if State.closed or not Settings.spinReward or State.spinPending ~= pending then return false end
            State.armSpinPendingTimeout(pending)
            UI.spinDiag("[Spin] recovery dispatched=" .. tostring(attempted and dispatched)
                .. "; awaiting LastSpin confirmation: " .. tostring(detail))
            return attempted and dispatched
        end
        State.cancelTaskField("spinPendingTask")
        if pending.recoverAt then State.cancelSpinClockWake() end

        State.spinPending = nil
        State.spinConsumed = true
        State.spinConsumedIdentity = pending.identity
        State.spinSawExplicitEmpty = available == false
            and tostring(reason):find("^ui%.") == nil or false
        State.spinSawUiResetBlock = available == false
            and (reason == "ui.claimed" or reason == "ui.cooldown") or false
        State.spinLastAvailability = available
        State.spinFailedSignature = nil
        State.spinAvailability()
        UI.bumpActionCounter("spin", 1)
        UI.spinDiag("[Spin] confirmed generation=" .. tostring(pending.generation)
            .. " proof=" .. confirmedBy)
        return true
    end

    if available == false then
        if State.spinConsumed then
            local uiReason = tostring(reason):find("^ui%.") ~= nil
            if not uiReason then
                State.spinSawExplicitEmpty = true
            elseif reason == "ui.claimed" or reason == "ui.cooldown" then
                -- Textual CLAIMED/COOLDOWN is a semantic reset edge;
                -- WAIT/disabled/hidden alone can be click debounce and is ignored.
                State.spinSawUiResetBlock = true
            end
        end
        State.spinLastAvailability = false
        local uiReason = tostring(reason):find("^ui%.") ~= nil
        if not uiReason or reason == "ui.claimed" or reason == "ui.cooldown" then
            -- A semantic unavailable/cooldown edge rearms a failed generation.
            -- Hidden/disabled UI churn alone must not permit another request.
            State.spinFailedSignature = nil
        end
        UI.spinDiag("[Spin] unavailable reason=" .. tostring(reason))
        return false
    end

    if available == nil then
        UI.spinDiag(State.spinConsumed and "[Spin] waiting reset; state unknown"
            or "[Spin] unknown; no verified action path")
        return false
    end
    local previousAvailability = State.spinLastAvailability
    State.spinLastAvailability = true
    local identity = currentIdentity or signature
    local remote = State.resolveSpinRemote()
    if available == true and State.spinConsumed then
        local rearmed = State.spinSawExplicitEmpty
            or State.spinSawUiResetBlock
            or (identity ~= nil and identity ~= State.spinConsumedIdentity)
        if not rearmed then
            UI.spinDiag("[Spin] waiting reset signature=" .. tostring(signature))
            return false
        end
        State.spinConsumed = false
        State.spinSawExplicitEmpty = false
        State.spinSawUiResetBlock = false
        State.spinGeneration = (State.spinGeneration or 0) + 1
        State.spinFailedSignature = nil
        UI.spinDiag("[Spin] rearmed signature=" .. tostring(signature))
    elseif (State.spinGeneration or 0) == 0 and previousAvailability ~= true then
        State.spinGeneration = 1
    end
    if available == true and not remote then
        UI.spinDiag("[Spin] available but ClaimSpin remote missing", "WARN")
        return false
    end

    -- Stable positive identity belongs to the pending transaction. Timeouts do
    -- not consume it or discard late authoritative confirmations.
    local actionPath = remote.path
    local attemptKey = tostring(State.spinGeneration or 0) .. "|" .. tostring(identity)
        .. "|" .. tostring(actionPath)
    State.spinFailedSignature = nil


    local beforeSignalEpoch = State.spinSignalEpoch or 0
    local toggleGeneration = State.spinToggleGeneration or 0
    local pending = {
        signature = signature,
        identity = identity,
        generation = State.spinGeneration or 0,
        attemptKey = attemptKey,
        toggleGeneration = toggleGeneration,
        signalEpoch = beforeSignalEpoch,
        beforeLastSpin = State.spinObservedLastSpin,
        attempts = 1,
        pendingSince = tick(),
        path = actionPath,
    }
    State.spinPending = pending
    State.spinBusy = true
    local attempted, success, detail = State.callResolvedRemote(remote, "Spin")
    State.spinBusy = false
    if State.closed or not Settings.spinReward
        or toggleGeneration ~= (State.spinToggleGeneration or 0) then
        -- Never resurrect a yielded attempt after OFF/ON.
        if State.spinPending == pending then State.spinPending = nil end
        State.spinFailedSignature = attemptKey
        return false
    end
    if not attempted or not success then
        State.armSpinPendingTimeout(pending)
        UI.spinDiag("[Spin] attempt failed reason=" .. tostring(detail)
            .. "; waiting for state change", "WARN")
        return false
    end

    if State.spinPending ~= pending then return false end
    State.armSpinPendingTimeout(pending)
    UI.spinDiag("[Spin] dispatched path=" .. tostring(pending.path)
        .. " generation=" .. tostring(pending.generation) .. "; awaiting confirmation")
    return true
end

-- ============================ AUTO TELEPORT ENERGY ============================
State.energyTPPositions = {
    Vector3.new(-219.62, 3.86, -2.09),
    Vector3.new(-109.45, 3.96, 217.53),
    Vector3.new(90.76, 3.86, -185.91),
    Vector3.new(-106.59, 19.96, -231.11),
    Vector3.new(94.21, 19.86, 236.72),
    Vector3.new(277.20, 19.96, 55.58),
}
State.energyTPToken = 0

State.energyTPSetStatus = function(text)
    if text == State.energyTPLastText then return end
    State.energyTPLastText = text
    if UI.energyTPStatus and UI.energyTPStatus.Parent then
        UI.setVisualProperty(UI.energyTPStatus, "Text", text)
    end
end

State.energyTPAlive = function(token)
    return State.running and not State.closed and Settings.energyTP
        and State.energyTPToken == token
end

-- Attend "seconds" secondes avec un compte a rebours ; false si le cycle est arrete.
State.energyTPWait = function(token, seconds, label)
    local endAt = os.clock() + seconds
    while os.clock() < endAt do
        if not State.energyTPAlive(token) then return false end
        local left = math.ceil(endAt - os.clock())
        State.energyTPSetStatus(string.format("%s (%d:%02d)", label, left // 60, left % 60))
        task.wait(0.25)
    end
    return State.energyTPAlive(token)
end

State.energyTPPressE = function()
    local root = getRoot()
    if not root then return end
    for _, prompt in ipairs(Services.Workspace:GetDescendants()) do
        if prompt:IsA("ProximityPrompt") and prompt.Enabled then
            local parent = prompt.Parent
            local pos = parent and (parent:IsA("BasePart") and parent.Position
                or (parent:IsA("Attachment") and parent.WorldPosition)) or nil
            if pos and (pos - root.Position).Magnitude <= prompt.MaxActivationDistance + 5 then
                if type(fireproximityprompt) == "function" then
                    pcall(fireproximityprompt, prompt)
                else
                    task.spawn(function()
                        pcall(function()
                            prompt:InputHoldBegin()
                            task.wait(math.max(prompt.HoldDuration, 0) + 0.1)
                            prompt:InputHoldEnd()
                        end)
                    end)
                end
            end
        end
    end
end

State.runEnergyTP = function(token)
    while State.energyTPAlive(token) do
        local root = getRoot()
        if not root then
            task.wait(1)
            continue
        end
        local startCFrame = root.CFrame

        local plan = {}
        for _, index in ipairs(Settings.energyTPSelected or {}) do
            if State.energyTPPositions[index] then plan[#plan + 1] = index end
        end
        if #plan == 0 then
            State.energyTPSetStatus("Choisis au moins une position")
            task.wait(1)
            continue
        end

        for step, index in ipairs(plan) do
            local pos = State.energyTPPositions[index]
            if not State.energyTPAlive(token) then return end
            local r = getRoot()
            if r then
                r.CFrame = CFrame.new(pos + Vector3.new(0, 3, 0))
                r.AssemblyLinearVelocity = Vector3.zero
            end
            local tag = "Position " .. index .. " (" .. step .. "/" .. #plan .. ")"
            if not State.energyTPWait(token, Settings.energyTPWaitBefore, tag .. " : E dans") then return end
            State.energyTPPressE()
            if not State.energyTPWait(token, Settings.energyTPWaitAfter, tag .. " : suite dans") then return end
        end

        -- Retour a la position de depart, puis pause avant le prochain cycle
        local r = getRoot()
        if r then
            r.CFrame = startCFrame
            r.AssemblyLinearVelocity = Vector3.zero
        end
        if not State.energyTPWait(token, Settings.energyTPInterval * 60, "Prochain cycle dans") then return end
    end
end

State.setEnergyTP = function(enabled)
    Settings.energyTP = enabled and true or false
    State.energyTPToken = (State.energyTPToken or 0) + 1
    if Settings.energyTP then
        task.spawn(State.runEnergyTP, State.energyTPToken)
    else
        State.energyTPSetStatus("Off")
    end
end
-- ==============================================================================

startLoops = function()
    if State.closed or not State.running or not State.backendReady or State.loopsStarted
        or (_G and _G.MergeShopRunId ~= RUN_ID) then
        return
    end
    State.loopsStarted = true
    if Settings.perfDiag then
        State.perfStats = State.perfStats or {}
        State.perfScans = State.perfScans or {}
        State.remoteCount = State.remoteCount or {}
    end
    local function perf(name, fn)
        return State.perfCall(name, fn)
    end
    enqueueBootstrap("anti-afk", updateAntiAfk)
    enqueueBootstrap("energy-tp", function()
        if Settings.energyTP then State.setEnergyTP(true) end
    end)
    enqueueBootstrap("live-stats", function()
        Stats.watchLeaderstats()
        Stats.requestRefresh("boot")
    end)
    -- Toggle-on gets one immediate evaluation; replica/UI/world events remain
    -- the primary coalesced wake path.
    local function initSpin()
        if Settings.spinReward then
            State.ensureSpinUiWatch(true)
            State.requestSpinWake("bootstrap")
        end
    end
    local function initObby()
        if Settings.handleObstacleCourse then
            State.ensureObbyUiWatch(true)
            State.ensureObbyWorldWatch()
            State.requestObbyWake("bootstrap", false)
        end
    end
    enqueueBootstrapWorker("grid", function()
        local deferredFrames = 0
        while State.running do
            if tick() - Perf.lastOrdersFrame < 0.015 then
                task.wait()
                if not runIsCurrent() then break end
            end
            local gridEnabled = Settings.processGrid or Settings.claimInbox
            local status
            if gridEnabled and not automationPausedForUi() then
                Perf.lastMergeFrame = tick()
                local _, result = perf("grid", processGrid)
                status = result
            end
            -- Normal and Event consume the same user-selected merge cadence.
            local waitTime = gridEnabled
                and State.sharedMergeInterval(Settings.mergeSpeed) or 1.0
            -- One process pass can commit at most one Remote, so the selected
            -- slider cadence is itself the non-burst spacing. A pass that could
            -- not start (shared frame taken by an Event step or a pickup) sent
            -- nothing: retry on the next frame, bounded, instead of losing a
            -- whole interval.
            if status == "deferred" and deferredFrames < 30 then
                deferredFrames = deferredFrames + 1
                task.wait()
            else
                deferredFrames = 0
                task.wait(waitTime)
            end
        end
    end)
    -- EventMergeGrid is revision-driven. Replica OnChange notifications perform
    -- normal work; this loop is only a rare recovery path for a missed signal.
    enqueueBootstrap("event-bootstrap", function()
        if Settings.mergeEvent and State.scheduleEventGridStep then
            State.scheduleEventGridStep("bootstrap", 0, false)
        end
    end)
    enqueueBootstrapWorker("event-watchdog", function()
        while State.running do
            if Settings.mergeEvent and not automationPausedForUi()
                and not State.eventGridBusy and not State.eventWakeQueued and not State.eventFrameStepQueued
                and (State.eventPendingDeadlineExpired
                    or tick() - (State.eventLastWakeAt or 0) >= 15) then
                State.requestEventGridWake("recovery-watchdog")
            end
            task.wait(1.0)
        end
    end)
    enqueueBootstrapWorker("bubble", function()
        while State.running do
            if Settings.clearBubbles and not Settings.processGrid and not automationPausedForUi() then
                pcall(function()
                    -- Standalone Bubble Break: one real bubble per pass, no locked
                    -- fallback, pressure-limited -- keeps FPS stable when used alone.
                    breakExistingBubbles(nil, 1, false)
                end)
            end
            task.wait(Settings.processGrid and 1.4 or LOOP.bubbles)
        end
    end)
    enqueueBootstrap("spin", initSpin)
    enqueueBootstrap("obby", initObby)
    task.spawn(function()
        while State.running do
            if Settings.collectDrops and not automationPausedForUi() then
                local added = State.reconcilePickupFolders and State.reconcilePickupFolders(false) or 0
                if added > 0 or hasActionablePickup() then
                    State.requestPickupWake("recovery-watchdog")
                end
            end
            task.wait(LOOP.pickup)
        end
    end)
    enqueueBootstrapWorker("build", function()
        while State.running do
            if (Settings.constructBuilding or State.currentBuild) and not automationPausedForUi() then
                perf("build", function() safeCall("BuildLoop", processBuild) end)
            end
            task.wait(State.currentBuild and 0.45 or LOOP.build)
        end
    end)
    enqueueBootstrap("daily", function()
        Daily.requestWake("bootstrap")
    end)
    enqueueBootstrapWorker("merchant", function() task.wait(1.5)
        while State.running do
            if (Settings.vendorAutoFree or State.vendorActive) and not automationPausedForUi() then
                perf("vendor", function() safeCall("MerchantLoop", buyFreeVendorOffers) end)
            end
            task.wait(LOOP.vendor)
        end
    end)
    enqueueBootstrap("merchant-live-sync", function()
        if State.startVendorLiveSync then State.startVendorLiveSync() end
    end)
    -- Ensure Auto Orders runs independently of grid processing
    enqueueBootstrapWorker("orders", function()
        while State.running do
            if tick() - Perf.lastMergeFrame < 0.015 then
                task.wait()
                if not runIsCurrent() then break end
            end
            Perf.lastOrdersFrame = tick()
            if Settings.completeTasks and not automationPausedForUi() then
                perf("orders", State.completeOrders)
            end
            local orderSpeed = math.clamp(tonumber(Settings.orderSpeed) or 5, 1, 10)
            local orderFloor = orderSpeed >= 9 and 0.08 or (orderSpeed >= 7 and 0.12 or 0.18)
            local waitTime = Settings.completeTasks and speedInterval(Settings.orderSpeed, 1.00, orderFloor) or 1.0
            task.wait(waitTime)
        end
    end)
    enqueueBootstrapWorker("walk-speed", function()
        while State.running do
            if Settings.walkSpeed and Settings.walkSpeed ~= 16 and player then
                pcall(function()
                    local hum = player.Character and player.Character:FindFirstChild("Humanoid")
                    if hum and hum.WalkSpeed ~= Settings.walkSpeed then
                        hum.WalkSpeed = Settings.walkSpeed
                    end
                end)
            end
            task.wait(LOOP.walkSpeed)
        end
    end)
    enqueueBootstrapWorker("tip-jar", function()
        while State.running do
            if Settings.autoTipJar and not automationPausedForUi() then
                pcall(triggerTipJar)
            end
            task.wait(0.45)
        end
    end)

    -- Slow Auto Obby safety net. The normal start is owned by the one-shot
    -- scheduleObbyClockWake task.delay armed with the full remaining cooldown;
    -- this loop exists only to recover a wake that was lost (task cancelled,
    -- readyAt moved while nothing was scheduled). It sends no Remote, runs no
    -- scan, refreshes no UI, and does nothing at all while Auto Obby is off.
    enqueueBootstrapWorker("obby-watchdog", function()
        while State.running do
            task.wait(50)
            if not runIsCurrent() then break end
            if Settings.handleObstacleCourse and not State.dragActive then
                local readyAt = tonumber(State.obbyReadyAt)
                local overdue = readyAt ~= nil and os.time() >= readyAt
                -- Only step in when nothing is armed, or the armed wake is late.
                local armed = State.obbyClockDue ~= nil
                    and (tonumber(State.obbyClockDue) or 0) > tick()
                if (overdue or readyAt == nil) and not armed
                    and not State.obbyPendingStart and State.requestObbyWake then
                    State.requestObbyWake("watchdog", false)
                end
            end
        end
    end)

    -- Dedicated one-second clock worker. The Home "Time" row and the Obby
    -- countdown used to ride on the two-second stats worker, which is also
    -- skipped while automation is paused: that is what made both look late.
    -- This loop only recomputes two labels from their own timestamps, sends no
    -- Remote, touches no gameplay state and never uses RenderStepped, so a
    -- skipped tick shows the correct value on the next one instead of
    -- catching up one second at a time.
    enqueueBootstrapWorker("ui-clock", function()
        while State.running do
            task.wait(1)
            if not runIsCurrent() then break end
            if not State.dragActive then
                if UI.serverTime then
                    UI.setVisualProperty(UI.serverTime, "Text",
                        State.formatTimeInServer(State.serverElapsedSeconds()))
                end
                if UI.obbyPreviewSub and UI.obbyPreviewSub.Parent
                    and UI.obbyPreviewRow and UI.obbyPreviewRow.Visible then
                    UI.refreshObbyCountdown()
                end
            end
        end
    end)

    local frames, last = 0, tick()
    -- Keep render FPS and deferred UI work on their original render phase.
    UI.trackConnection(Services.RunService.RenderStepped:Connect(function()
        if State.running then
            frames = frames + 1
            if UI.stepWindowDrag then UI.stepWindowDrag() end
            if UI.stepObbyOrbit then UI.stepObbyOrbit() end
            if UI.dragFlushStage and not State.dragActive then
                UI.stepDeferredAfterDrag()
            elseif UI.pendingVisualDirty and not State.dragActive then
                UI.flushPendingVisuals()
            end
            if UI.stepNumberAnims then UI.stepNumberAnims() end
        end
    end))
    enqueueBootstrapWorker("stats", function()
        while State.running do
            task.wait(2)
            if not runIsCurrent() then break end
            local fpsValue = math.floor(frames / math.max(tick() - last, 0.001))
            State.lastFps = fpsValue
            frames, last = 0, tick()
            if UI.stats.fps then UI.setVisualProperty(UI.stats.fps, "Text", tostring(fpsValue)) end
            if player then
                local ok, ping = pcall(function()
                    return math.floor(player:GetNetworkPing() * 1000)
                end)
                if ok then
                    local pingText = tostring(ping) .. " ms"
                    if UI.stats.ping then UI.setVisualProperty(UI.stats.ping, "Text", tostring(ping)) end
                    if UI.serverPing then UI.setVisualProperty(UI.serverPing, "Text", pingText) end
                end
            end
            local playerCountText = #Services.Players:GetPlayers() .. " / " .. Services.Players.MaxPlayers
            if UI.stats.players then UI.setVisualProperty(UI.stats.players, "Text", playerCountText) end
            if UI.serverPlayers then UI.setVisualProperty(UI.serverPlayers, "Text", playerCountText) end
            if UI.infoPlayers then
                UI.setVisualProperty(UI.infoPlayers, "Text", tostring(#Services.Players:GetPlayers()))
            end
            if not automationPausedForUi() then
                perf("stats", Stats.update)
            end
            if tick() - (State.lastHousekeep or 0) >= 60 then
                State.lastHousekeep = tick()
                pcall(function()
                    UI.pruneRegistries()
                    local nowClock = os.clock()
                    for _, key in ipairs(State.keySnapshot(Limiter.nextAt)) do
                        local at = Limiter.nextAt[key]
                        if nowClock - at > 300 then Limiter.nextAt[key] = nil end
                    end
                end)
            end
        end
    end)
end


State.bootClockStarted = os.clock()
Stats.loadSettings()

State.bootOk, State.bootErr = pcall(UI.createShell)

if not State.bootOk then
    UI.bootError(State.bootErr)
else
    enqueueBootstrap("ui-home", function()
        State.bootOk, State.bootErr = pcall(UI.buildHome)
        if not runIsCurrent() then return end
        if not State.bootOk then
            UI.showNotification("Home build error", tostring(State.bootErr):sub(1, 120), 8)
        end
    end)
    enqueueBootstrap("ui-pages", function()
        State.bootOk, State.bootErr = pcall(function()
            buildPages()
        end)
        State.uiPagesReady = State.bootOk == true
        if not runIsCurrent() then return end
        if not State.bootOk then
            UI.showNotification("Pages build error", tostring(State.bootErr):sub(1, 120), 8)
        end
    end)
    enqueueBootstrap("ui-theme", function()
        UI.applyTheme()
    end)
    enqueueBootstrap("ui-font", function()
        UI.applyFont()
    end)
    enqueueBootstrap("ui-finalize", function()
        if not runIsCurrent() then return end
        State.bootFinalSize = UI.main.Size
        State.bootFinalPosition = UI.main.Position
        State.bootFinalTransparency = UI.transparencyFor("main") or 0
        UI.switchPage("Auto")
        UI.main.Size = State.bootFinalSize
        UI.main.BackgroundTransparency = State.bootFinalTransparency
        if UI.playOpeningAnimation then
            UI.playOpeningAnimation(State.bootFinalPosition)
        else
            UI.main.Position = State.bootFinalPosition
            UI.main.Visible = true
        end
        UI.showNotification(SCRIPT_NAME, "Loaded " .. SCRIPT_VERSION, 4)
    end)

    enqueueBootstrap("backend", function()
        if State.uiPagesReady ~= true then
            UI.log("[Backend] skipped because the UI pages did not finish building", "Backend", "ERROR")
            return
        end
        local ok, err = xpcall(initBackend, debug.traceback)
        if not runIsCurrent() then return end
        if not ok then
            UI.log("[Backend] init failed: " .. tostring(err), "Backend", "ERROR")
            return
        end
        local valid, reason = verifyBackend()
        if not valid then
            UI.log("[Backend] verification failed: " .. tostring(reason), "Backend", "ERROR")
            return
        end
        State.backendReady = true
        State.bootDuration = os.clock() - State.bootClockStarted
        startLoops()
    end)
    enqueueBootstrap("home-metadata", function()
        if State.startHomeMetadata then State.startHomeMetadata() end
    end)
    -- The Info modal is NOT pre-built any more: it is created on first request.
    -- The only thing warmed at boot is the creator/game metadata cache, which
    -- the always-visible Home GAME card needs anyway, so the first Info opening
    -- still finds its external data ready without paying for the panel.
    ensureBootstrapPump()
end
