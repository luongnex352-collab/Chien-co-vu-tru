<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Chiến Cơ Vũ Trụ - Vòng Quay & Shop</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; touch-action: none; }
    body {
      background: #070b19;
      color: #fff;
      font-family: system-ui, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      overflow: hidden;
      gap: 8px;
    }
    #hud {
      width: 100%;
      max-width: 410px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      padding: 6px 10px;
      font-size: 13px;
      font-weight: 700;
      background: rgba(20, 32, 66, 0.85);
      border-radius: 8px;
    }
    .hud-btn {
      padding: 4px 8px;
      font-size: 12px;
      font-weight: 700;
      border: 1px solid #4d7cff;
      border-radius: 6px;
      background: #142247;
      color: #fff;
      cursor: pointer;
    }
    .hud-btn.spin {
      background: linear-gradient(135deg, #ff9f1c, #ff595e);
      border-color: #ffd166;
    }
    .hud-btn.shop {
      background: #1d6f42;
      border-color: #4ef2a1;
    }
    canvas#game {
      background: radial-gradient(circle at top, #15254d, #070b19 75%);
      border: 1px solid #28407a;
      border-radius: 10px;
      max-width: 96vw;
      max-height: 66vh;
    }
    #controls {
      width: 100%;
      max-width: 410px;
      display: flex;
      gap: 12px;
      padding: 0 8px;
    }
    .ctrl-btn {
      flex: 1;
      padding: 12px 0;
      font-size: 20px;
      font-weight: 700;
      border: 1px solid #3c5ca8;
      border-radius: 10px;
      background: #111c3a;
      color: #fff;
      user-select: none;
    }
    .ctrl-btn:active { background: #264285; }

    /* Modal chung */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(4, 7, 18, 0.86);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 20;
      padding: 16px;
    }
    .modal-box {
      width: 100%;
      max-width: 350px;
      background: #0d1630;
      border: 1px solid #4d7cff;
      border-radius: 14px;
      padding: 16px;
      text-align: center;
    }
    .wheel-wrap {
      position: relative;
      width: 230px;
      height: 230px;
      margin: 12px auto;
    }
    .pointer {
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-left: 11px solid transparent;
      border-right: 11px solid transparent;
      border-top: 22px solid #ffd166;
      z-index: 5;
      filter: drop-shadow(0 2px 4px rgba(0,0,0,0.7));
    }
    canvas#wheelCanvas {
      width: 230px;
      height: 230px;
      border-radius: 50%;
      transition: transform 3.2s cubic-bezier(0.17, 0.89, 0.25, 1);
    }
    .status-text {
      min-height: 22px;
      margin: 8px 0;
      font-size: 13px;
      font-weight: 700;
      color: #4ef2a1;
    }
    .shop-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #142247;
      border: 1px solid #2e488a;
      border-radius: 10px;
      padding: 10px 12px;
      margin-top: 8px;
      text-align: left;
      font-size: 13px;
    }
    .modal-actions {
      display: flex;
      gap: 8px;
      justify-content: center;
      margin-top: 12px;
    }
    .action-btn {
      padding: 7px 14px;
      border: none;
      border-radius: 8px;
      font-weight: 700;
      font-size: 13px;
      color: #fff;
      background: #4d7cff;
      cursor: pointer;
    }
    .action-btn.secondary { background: #26355e; }
    .action-btn:disabled { opacity: 0.45; cursor: not-allowed; }

    #msg {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: rgba(10, 16, 34, 0.95);
      border: 1px solid #4d7cff;
      padding: 20px 24px;
      border-radius: 12px;
      text-align: center;
      display: none;
      z-index: 15;
    }
    #msg button {
      margin-top: 12px
      
       
