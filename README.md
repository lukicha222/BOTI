script_name("BondMenu GUI")
script_author("MORALES FAMYL")

local sampev = require 'lib.samp.events'

local menu = false
local selected = 1

local items = {
    "💼 სამუშაოები",
    "⛏️ შახტა",
    "🚗 მანქანები",
    "🏦 ბანკი",
    "⚙️ პარამეტრები"
}

function main()
    while true do
        wait(0)

        if isKeyJustPressed(0x71) then -- F2
            menu = not menu
        end

        if menu then
            drawMenu()
            controls()
        end
    end
end

function drawMenu()
    local x, y = 500, 250
    local width, height = 250, 200

    -- Background
    renderDrawBox(x, y, width, height, 0xAA000000)

    -- Title
    renderDrawText("BOND MENU", x + 60, y + 10, 0xFFFFFFFF)

    for i, v in ipairs(items) do
        local color = 0xFFFFFFFF
        local offsetY = y + 40 + (i * 20)

        if i == selected then
            color = 0xFF00FF00
            renderDrawText("> " .. v, x + 20, offsetY, color)
        else
            renderDrawText("  " .. v, x + 20, offsetY, color)
        end
    end
end

function controls()
    if isKeyJustPressed(0x28) then -- DOWN
        selected = selected + 1
        if selected > #items then selected = 1 end
    end

    if isKeyJustPressed(0x26) then -- UP
        selected = selected - 1
        if selected < 1 then selected = #items end
    end

    if isKeyJustPressed(0x0D) then -- ENTER
        if selected == 1 then
            sampAddChatMessage("💼 Jobs opened", -1)
        elseif selected == 2 then
            sampAddChatMessage("⛏️ Mining started", -1)
        elseif selected == 3 then
            sampAddChatMessage("🚗 Vehicle menu", -1)
        elseif selected == 4 then
            sampAddChatMessage("🏦 Bank opened", -1)
        elseif selected == 5 then
            sampAddChatMessage("⚙️ Settings", -1)
        end
    end
end
