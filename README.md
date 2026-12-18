<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>La mar sabor peruano — Comandas</title>
<style>
:root{--deep:#0b2b2e;--teal:#16484b;--foam:#f4efe4;--sand:#e7ddc6;--coral:#d8662f;--coral-dark:#b94f1f;--gold:#c8973f;--ok:#3f7d52;--warn:#c8973f;--late:#b3402f;--line:rgba(11,43,46,0.12);--barra:#4a2d7a;}
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:system-ui,-apple-system,sans-serif;background:var(--foam);color:var(--deep);min-height:100vh;}
button{font-family:inherit;cursor:pointer;border:none;background:none;}
input,select,textarea{font-family:inherit;}
#launcher{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:32px 20px;}
.l-mark{font-size:12px;text-transform:uppercase;letter-spacing:0.18em;color:var(--coral-dark);font-weight:700;margin-bottom:8px;}
.l-title{font-size:36px;font-weight:700;color:var(--deep);text-align:center;margin-bottom:6px;}
.l-sub{color:var(--teal);opacity:0.7;margin-bottom:32px;font-size:15px;text-align:center;}
.l-grid{display:flex;flex-direction:column;gap:12px;width:100%;max-width:370px;}
.l-card{background:white;border:1px solid var(--line);border-radius:14px;padding:18px;display:flex;align-items:center;gap:14px;text-align:left;}
.l-card:hover{transform:translateY(-2px);box-shadow:0 8px 20px rgba(11,43,46,0.10);}
.l-icon{width:42px;height:42px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:20px;flex-shrink:0;}
.l-card.mesero .l-icon{background:#fdeee1;}.l-card.cocina .l-icon{background:#e9f0ea;}.l-card.barra .l-icon{background:#ede8f5;}.l-card.admin .l-icon{background:#eee7d4;}
.l-text strong{display:block;font-size:15px;font-weight:700;}.l-text span{font-size:12px;color:var(--teal);opacity:0.7;}
.l-foot{margin-top:24px;font-size:12px;color:var(--teal);opacity:0.45;text-align:center;}
.topbar{background:var(--deep);color:var(--foam);padding:13px 16px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:50;}
.topbar.barra-top{background:var(--barra);}
.topbar-back{color:var(--foam);opacity:0.7;font-size:13px;}
.topbar-brand{font-size:16px;font-weight:700;}
.topbar-role{font-size:11px;text-transform:uppercase;letter-spacing:0.1em;background:rgba(244,239,228,0.12);padding:5px 10px;border-radius:20px;}
.conn-dot{width:8px;height:8px;border-radius:50%;background:#666;display:inline-block;margin-right:5px;}.conn-dot.on{background:#4caf50;}
#mesero-view{padding-bottom:130px;}
.sec-label{font-size:11px;text-transform:uppercase;letter-spacing:0.1em;color:var(--coral-dark);font-weight:700;padding:14px 16px 7px;}
.table-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;padding:0 16px 8px;}
.tbl-btn{background:white;border:2px solid var(--line);border-radius:10px;padding:10px 0 6px;text-align:center;font-weight:700;font-size:15px;color:var(--deep);line-height:1.2;}
.tbl-btn.occupied{background:#fff3ec;border-color:var(--coral);color:var(--coral-dark);}
.tbl-btn.active{background:var(--deep);color:var(--foam);border-color:var(--deep);}
.tbl-btn.occupied.active{background:var(--coral-dark);color:white;border-color:var(--coral-dark);}
.tbl-btn.ready{background:#e6efe9;border-color:var(--ok);color:var(--ok);}
.tbl-sub{display:block;font-size:9px;font-weight:600;opacity:0.65;text-transform:uppercase;margin-top:2px;}
.tbl-legend{display:flex;gap:12px;padding:0 16px 8px;font-size:11px;color:var(--teal);opacity:0.65;flex-wrap:wrap;}
.tbl-legend span{display:flex;align-items:center;gap:5px;}
.tbl-legend i{width:10px;height:10px;border-radius:3px;display:inline-block;}
.tbl-legend i.lib{background:white;border:1.5px solid var(--line);}.tbl-legend i.occ{background:#fff3ec;border:1.5px solid var(--coral);}.tbl-legend i.rdy{background:#e6efe9;border:1.5px solid var(--ok);}
.hora-box{background:white;border:2px solid var(--gold);border-radius:12px;margin:0 16px 12px;padding:13px;}
.hora-box-title{font-size:11px;font-weight:700;color:var(--gold);text-transform:uppercase;letter-spacing:0.07em;margin-bottom:9px;}
.hora-opts{display:flex;gap:7px;flex-wrap:wrap;}
.hora-opt{padding:7px 12px;border-radius:20px;font-size:12px;font-weight:600;background:var(--foam);border:1.5px solid var(--line);color:var(--deep);}
.hora-opt.sel{background:var(--gold);border-color:var(--gold);color:white;}
.hora-custom{display:flex;align-items:center;gap:8px;margin-top:9px;}
.hora-custom input{border:1.5px solid var(--line);border-radius:8px;padding:7px 9px;font-size:14px;width:105px;background:var(--foam);}
.hora-custom label{font-size:12px;color:var(--teal);}
.edit-banner{background:var(--coral);color:white;padding:11px 16px;margin:0 16px 10px;border-radius:11px;font-size:13px;font-weight:700;display:flex;justify-content:space-between;}
.edit-banner span{opacity:0.85;font-weight:500;}
.edit-box{background:white;border:2px solid var(--coral);border-radius:12px;margin:0 16px 12px;overflow:hidden;}
.edit-box-head{background:#fff3ec;padding:9px 13px;font-size:12px;font-weight:700;color:var(--coral-dark);display:flex;justify-content:space-between;}
.edit-item{display:flex;justify-content:space-between;align-items:center;padding:10px 13px;border-top:1px solid var(--line);}
.edit-item-name{font-size:13px;font-weight:600;flex:1;}
.edit-item-price{font-size:11px;color:var(--teal);opacity:0.6;margin-top:1px;}
.especial-box{background:white;border:2px dashed var(--coral);border-radius:12px;margin:0 16px 12px;padding:13px;}
.especial-title{font-size:11px;font-weight:700;color:var(--coral-dark);text-transform:uppercase;letter-spacing:0.07em;margin-bottom:9px;}
.especial-row{display:flex;gap:8px;margin-bottom:0;}
.especial-input{flex:1;border:1.5px solid var(--line);border-radius:8px;padding:9px 12px;font-size:14px;background:var(--foam);}
.especial-cant{width:60px;border:1.5px solid var(--line);border-radius:8px;padding:9px 8px;font-size:14px;background:var(--foam);text-align:center;}
.especial-add-btn{background:var(--coral);color:white;padding:9px 14px;border-radius:8px;font-weight:700;font-size:13px;}
.especial-item{display:flex;justify-content:space-between;align-items:center;background:#fff3ec;border:1px solid var(--coral);border-radius:9px;padding:10px 13px;margin:0 16px 7px;}
.especial-item-name{font-weight:600;font-size:14px;color:var(--coral-dark);}
.especial-item-sub{font-size:11px;color:var(--coral-dark);opacity:0.7;margin-top:2px;}
.alerta-listo{background:var(--ok);color:white;margin:0 16px 12px;border-radius:12px;padding:14px;display:flex;align-items:center;gap:12px;}
.alerta-listo-icon{font-size:24px;}
.alerta-listo-text strong{display:block;font-size:15px;font-weight:800;}
.alerta-listo-text span{font-size:12px;opacity:0.85;}
.cat-title{font-size:13px;color:var(--teal);font-weight:700;padding:13px 16px 5px;display:flex;align-items:center;gap:8px;}
.cat-title::after{content:"";flex:1;height:1px;background:var(--line);}
.cat-title.bev{color:var(--barra);}
.dish-row{display:flex;justify-content:space-between;align-items:center;background:white;border:1px solid var(--line);border-radius:11px;padding:11px 13px;margin:0 16px 7px;}
.dish-row.bev-dish{border-left:3px solid var(--barra);}
.dish-row.agotado{opacity:0.45;}
.dish-name{font-weight:600;font-size:14px;}
.dish-price{font-size:12px;color:var(--teal);opacity:0.65;margin-top:2px;}
.bev-tag{font-size:10px;background:#ede8f5;color:var(--barra);padding:2px 7px;border-radius:10px;font-weight:700;display:inline-block;margin-top:2px;}
.inv-badge{font-size:11px;font-weight:700;padding:1px 7px;border-radius:20px;margin-left:5px;}
.inv-badge.ok{background:#e6efe9;color:var(--ok);}.inv-badge.low{background:#fdf3da;color:var(--gold);}.inv-badge.out{background:#fdeee1;color:var(--late);}
.precio-var-badge{font-size:11px;background:#fdf3da;color:#8a6a1a;padding:2px 8px;border-radius:20px;font-weight:700;margin-left:6px;}
.dish-add{width:32px;height:32px;border-radius:50%;background:var(--coral);color:white;font-size:20px;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.dish-add.bev-add{background:var(--barra);}
.qty-row{display:flex;align-items:center;gap:9px;}
.qty-row button{width:28px;height:28px;border-radius:50%;background:var(--sand);color:var(--deep);font-size:16px;font-weight:700;}
.qty-row span{min-width:14px;text-align:center;font-weight:700;}
.cart-bar{position:fixed;bottom:0;left:0;right:0;background:var(--deep);color:var(--foam);padding:12px 16px;box-shadow:0 -4px 16px rgba(0,0,0,0.15);}
.cart-row1{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;}
.cart-info-name{font-size:15px;font-weight:700;}.cart-info-sub{font-size:12px;opacity:0.65;margin-top:2px;}
.cart-btns{display:flex;gap:8px;}
.cbtn{flex:1;padding:11px 0;border-radius:10px;font-weight:700;font-size:13px;text-align:center;color:white;}
.cbtn.food{background:var(--coral);}.cbtn.bev{background:var(--barra);}.cbtn.both{background:var(--ok);}.cbtn.save{background:var(--ok);}
.cbtn:disabled{background:#5b6b69;color:rgba(244,239,228,0.4);cursor:not-allowed;}
.toast{position:fixed;top:65px;left:50%;transform:translateX(-50%);background:var(--ok);color:white;padding:11px 20px;border-radius:30px;font-weight:700;font-size:13px;z-index:200;box-shadow:0 6px 18px rgba(0,0,0,0.2);}
.kds-wrap{padding:16px;}
.kds-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px;flex-wrap:wrap;gap:10px;}
.stats-row{display:flex;gap:10px;flex-wrap:wrap;}
.stat-pill{background:white;border-radius:12px;padding:9px 14px;border:1px solid var(--line);min-width:80px;}
.stat-num{font-size:24px;font-weight:800;line-height:1;}.stat-lbl{font-size:10px;text-transform:uppercase;letter-spacing:0.07em;color:var(--teal);opacity:0.7;margin-top:2px;}
.print-all-btn{background:var(--teal);color:white;padding:9px 16px;border-radius:8px;font-weight:700;font-size:13px;}
.kanban{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;}
.kanban.two{grid-template-columns:repeat(2,1fr);}
.k-col-title{font-size:12px;text-transform:uppercase;letter-spacing:0.07em;color:var(--teal);font-weight:700;margin-bottom:10px;display:flex;align-items:center;gap:6px;}
.k-count{background:var(--teal);color:white;border-radius:20px;font-size:11px;padding:2px 8px;}
.order-card{background:white;border-radius:12px;padding:13px 13px 13px 17px;margin-bottom:11px;border:2px solid var(--line);position:relative;overflow:hidden;}
.order-card.warn{border-color:var(--warn);}.order-card.late{border-color:var(--late);background:#fdf4f2;}.order-card.programado{border-color:var(--gold);background:#fdfaf0;}
.oc-bar{position:absolute;left:0;top:0;bottom:0;width:5px;background:var(--ok);}
.order-card.warn .oc-bar{background:var(--warn);}.order-card.late .oc-bar{background:var(--late);}.order-card.programado .oc-bar{background:var(--gold);}
.oc-head{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:4px;}
.oc-mesa{font-size:19px;font-weight:800;}.oc-timer{font-size:13px;font-weight:800;}
.oc-timer.ok{color:var(--ok);}.oc-timer.warn{color:var(--warn);}.oc-timer.late{color:var(--late);}.oc-timer.prog{color:var(--gold);}
.oc-prog{display:inline-flex;align-items:center;gap:4px;background:#fdf3da;border:1px solid var(--gold);border-radius:20px;padding:3px 9px;font-size:11px;font-weight:700;color:#8a6a1a;margin-bottom:6px;}
.oc-meta{font-size:11px;color:var(--teal);opacity:0.6;margin-bottom:7px;}
.oc-item{font-size:13px;padding:2px 0;}.oc-note{font-size:11px;color:var(--coral-dark);font-style:italic;padding-left:11px;}
.oc-actions{margin-top:9px;display:flex;gap:6px;flex-wrap:wrap;}
.oc-actions button{flex:1;min-width:70px;padding:8px 0;border-radius:8px;font-weight:700;font-size:11px;text-transform:uppercase;}
.btn-start{background:var(--deep);color:var(--foam);}.btn-ready{background:var(--ok);color:white;}.btn-deliver{background:var(--coral);color:white;}.btn-bev-ready{background:var(--barra);color:white;}
.btn-print-cmd{background:var(--sand);color:var(--deep);border:1px solid var(--line);}
.btn-cancel{background:transparent;color:var(--late);border:1.5px solid var(--late);}
.empty-col{text-align:center;color:var(--teal);opacity:0.4;font-size:13px;padding:26px 0;border:1.5px dashed var(--line);border-radius:12px;}
#admin-view{max-width:980px;margin:0 auto;padding:16px;}
.tabs{display:flex;gap:7px;margin-bottom:16px;flex-wrap:wrap;align-items:center;}
.tab-btn{padding:8px 14px;border-radius:30px;font-size:13px;font-weight:700;background:white;border:1px solid var(--line);color:var(--teal);}
.tab-btn.active{background:var(--deep);color:var(--foam);border-color:var(--deep);}
.reset-btn{margin-left:auto;background:transparent;border:1px solid var(--late);color:var(--late);padding:7px 12px;border-radius:8px;font-size:12px;font-weight:700;}
.a-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:11px;margin-bottom:18px;}
.a-card{background:white;border-radius:12px;padding:15px;border:1px solid var(--line);}
.a-num{font-size:26px;font-weight:800;}.a-lbl{font-size:12px;color:var(--teal);opacity:0.65;margin-top:3px;}
.a-title{font-size:16px;font-weight:700;margin-bottom:11px;}
table{width:100%;border-collapse:collapse;background:white;border-radius:12px;overflow:hidden;border:1px solid var(--line);}
th{text-align:left;font-size:11px;text-transform:uppercase;letter-spacing:0.06em;color:var(--teal);opacity:0.7;padding:10px 12px;border-bottom:1px solid var(--line);}
td{padding:10px 12px;border-bottom:1px solid var(--line);font-size:13px;}tr:last-child td{border-bottom:none;}
.chip{font-size:11px;font-weight:700;padding:3px 9px;border-radius:20px;text-transform:uppercase;}
.chip.pendiente{background:#fdeee1;color:var(--coral-dark);}.chip.preparacion{background:#fdf3da;color:var(--gold);}
.chip.listo{background:#e6efe9;color:var(--ok);}.chip.entregado{background:#e9e9e9;color:#666;}.chip.cancelado{background:#f5e0e0;color:var(--late);}
.mesas-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:11px;margin-bottom:18px;}
.mesa-card{background:white;border:2px solid var(--line);border-radius:12px;padding:13px;cursor:pointer;}
.mesa-card:hover{box-shadow:0 4px 14px rgba(11,43,46,0.10);}.mesa-card.ocupada{border-color:var(--coral);}.mesa-card.libre{opacity:0.4;cursor:default;}
.mc-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:5px;}
.mc-num{font-size:17px;font-weight:800;}
.mc-chip{font-size:10px;font-weight:700;padding:2px 8px;border-radius:20px;text-transform:uppercase;}
.mc-chip.ocupada{background:#fff3ec;color:var(--coral-dark);}.mc-chip.libre{background:#e9e9e9;color:#888;}
.mc-total{font-size:17px;font-weight:800;color:var(--ok);}
.mc-info{font-size:11px;color:var(--teal);opacity:0.65;margin-top:3px;}
.detalle-back{display:flex;align-items:center;gap:8px;font-weight:700;color:var(--coral-dark);font-size:14px;margin-bottom:13px;cursor:pointer;}
.pago-selector{display:flex;gap:8px;margin-bottom:12px;}
.pago-btn{flex:1;padding:10px;border-radius:9px;font-weight:700;font-size:13px;border:2px solid var(--line);background:white;color:var(--teal);}
.pago-btn.active{border-color:var(--deep);background:var(--deep);color:white;}
.propina-toggle{display:flex;align-items:center;gap:10px;background:#fdf3da;border:1.5px solid var(--gold);border-radius:10px;padding:11px 14px;margin-bottom:10px;cursor:pointer;}
.propina-toggle input{width:18px;height:18px;accent-color:var(--gold);cursor:pointer;}
.propina-toggle label{font-size:14px;font-weight:700;color:#8a6a1a;cursor:pointer;}
.factura-wrap{background:white;border-radius:12px;border:1px solid var(--line);padding:22px;max-width:100%;}
.factura-header{text-align:center;margin-bottom:16px;border-bottom:2px dashed #000;padding-bottom:13px;}
.factura-logo{font-size:22px;font-weight:800;color:var(--deep);}
.factura-sub{font-size:12px;color:#000;font-weight:600;margin-top:3px;}
.factura-meta{font-size:12px;color:#000;font-weight:700;margin-bottom:14px;display:flex;justify-content:space-between;flex-wrap:wrap;gap:4px;}
.fac-table{width:100%;border-collapse:collapse;margin-bottom:13px;table-layout:fixed;}
.fac-table th{font-size:10px;text-transform:uppercase;color:#000;font-weight:800;padding:4px 2px;border-bottom:2px solid #000;text-align:left;word-break:break-word;}
.fac-table th:last-child,.fac-table td:last-child{text-align:right;}
.fac-table th:first-child,.fac-table td:first-child{width:45%;}
.fac-table th:nth-child(2),.fac-table td:nth-child(2){width:10%;text-align:center;}
.fac-table th:nth-child(3),.fac-table td:nth-child(3){width:22%;text-align:right;}
.fac-table th:nth-child(4),.fac-table td:nth-child(4){width:23%;text-align:right;}
.fac-table td{padding:5px 2px;font-size:12px;border-bottom:1px solid #eee;word-break:break-word;}
.fac-cat-row td{font-size:10px;font-weight:800;color:#000;padding-top:10px;text-transform:uppercase;border-bottom:none;}
.fac-totales{border-top:2px dashed #000;padding-top:9px;}
.fac-row{display:flex;justify-content:space-between;font-size:13px;padding:4px 0;color:#000;font-weight:700;}
.fac-row.prop-note{font-size:11px;font-style:italic;font-weight:500;}
.fac-row.total{font-size:20px;font-weight:900;border-top:2px solid #000;margin-top:8px;padding-top:9px;}
.fac-footer{text-align:center;margin-top:16px;padding-top:13px;border-top:2px dashed #000;font-size:12px;color:#000;font-weight:600;}
.fac-footer strong{display:block;font-size:14px;color:#000;font-weight:800;margin-bottom:3px;}
.print-actions{display:flex;gap:10px;margin-top:14px;max-width:420px;margin-left:auto;margin-right:auto;}
.print-actions button{flex:1;padding:12px;border-radius:10px;font-weight:700;font-size:13px;}
.btn-print-fac{background:var(--deep);color:white;}.btn-volver{background:white;border:1.5px solid var(--line);color:var(--deep);}
.inv-wrap{margin-top:4px;}
.inv-cat-title{font-size:14px;font-weight:800;color:var(--teal);padding:13px 0 6px;border-bottom:1px solid var(--line);margin-bottom:8px;}
.inv-table{width:100%;border-collapse:collapse;background:white;border-radius:12px;overflow:hidden;border:1px solid var(--line);margin-bottom:16px;}
.inv-table th{text-align:left;font-size:11px;text-transform:uppercase;letter-spacing:0.06em;color:var(--teal);opacity:0.7;padding:10px 12px;border-bottom:1px solid var(--line);}
.inv-table td{padding:9px 12px;border-bottom:1px solid var(--line);font-size:13px;}
.inv-table tr:last-child td{border-bottom:none;}
.inv-table input[type=number]{border:1px solid var(--line);border-radius:6px;padding:5px 8px;font-size:13px;width:70px;text-align:center;background:var(--foam);}
.inv-save-btn{background:var(--ok);color:white;padding:10px 20px;border-radius:8px;font-weight:700;font-size:14px;margin-top:12px;}
.cierre-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:20px;}
.cierre-card{background:white;border-radius:12px;padding:16px;border:1px solid var(--line);text-align:center;}
.cierre-card .num{font-size:22px;font-weight:800;color:var(--ok);}
.cierre-card .lbl{font-size:12px;color:var(--teal);opacity:0.7;margin-top:4px;}
.cierre-card.gran-total{border-color:var(--deep);background:var(--deep);}
.cierre-card.gran-total .num{color:white;font-size:26px;}
.cierre-card.gran-total .lbl{color:rgba(244,239,228,0.7);}
.cierre-btn{background:var(--teal);color:white;padding:10px 20px;border-radius:9px;font-weight:700;font-size:13px;margin-top:4px;}
.filtro-fecha{display:flex;gap:10px;margin-bottom:14px;flex-wrap:wrap;align-items:center;}
.filtro-fecha input{border:1px solid var(--line);border-radius:8px;padding:8px 10px;font-size:13px;background:white;}
.filtro-fecha button{background:var(--deep);color:white;padding:8px 16px;border-radius:8px;font-weight:700;font-size:13px;}
.num-fac-row{font-size:12px;font-weight:700;color:var(--teal);margin-bottom:8px;}
#fac-print{display:none;}

#print-overlay{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:white;z-index:9999;padding:16px;overflow-y:auto;}
@media print{
  @page{margin:5mm;}
  body>*:not(#print-overlay){display:none!important;}
  #print-overlay{display:block!important;position:static!important;padding:0!important;width:100%!important;height:auto!important;}
  #print-overlay .no-print-btns{display:none!important;visibility:hidden!important;}
  #print-overlay *{color:#000!important;font-weight:700!important;background:white!important;opacity:1!important;-webkit-print-color-adjust:exact!important;print-color-adjust:exact!important;}
}
/* NOTA DE MESA */
.nota-mesa-box{background:white;border:2px solid var(--teal);border-radius:12px;margin:0 16px 12px;padding:13px;}
.nota-mesa-title{font-size:11px;font-weight:700;color:var(--teal);text-transform:uppercase;letter-spacing:0.07em;margin-bottom:8px;}
.nota-mesa-input{width:100%;border:1.5px solid var(--line);border-radius:8px;padding:9px 12px;font-size:14px;background:var(--foam);resize:none;}
/* MODAL RESUMEN */
.modal-overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(11,43,46,0.6);z-index:300;display:flex;align-items:flex-end;justify-content:center;}
.modal-box{background:var(--foam);border-radius:20px 20px 0 0;padding:20px;width:100%;max-width:500px;max-height:80vh;overflow-y:auto;}
.modal-title{font-size:18px;font-weight:800;margin-bottom:14px;display:flex;justify-content:space-between;align-items:center;}
.modal-close{font-size:22px;color:var(--teal);opacity:0.6;cursor:pointer;}
.modal-item{display:flex;justify-content:space-between;align-items:center;background:white;border-radius:10px;padding:11px 13px;margin-bottom:8px;}
.modal-item-name{font-weight:600;font-size:14px;}
.modal-item-price{font-size:13px;color:var(--teal);margin-top:2px;}
.modal-esp{background:#fff3ec;border-radius:10px;padding:11px 13px;margin-bottom:8px;}
.modal-esp-name{font-weight:600;font-size:14px;color:var(--coral-dark);}
.modal-esp-sub{font-size:11px;color:var(--coral-dark);opacity:0.7;margin-top:2px;}
.modal-nota{background:#e9f0ea;border-radius:10px;padding:11px 13px;margin-bottom:8px;font-size:13px;color:var(--teal);}
.modal-divider{height:1px;background:var(--line);margin:12px 0;}
.modal-total{display:flex;justify-content:space-between;font-size:17px;font-weight:800;margin-bottom:16px;}
.modal-send-btn{width:100%;padding:14px;border-radius:12px;font-weight:800;font-size:15px;color:white;text-align:center;}
.modal-send-btn.food{background:var(--coral);}
.modal-send-btn.bev{background:var(--barra);}
.modal-send-btn.both{background:var(--ok);}
@media(max-width:780px){.kanban{grid-template-columns:1fr;}.kanban.two{grid-template-columns:1fr;}.a-grid{grid-template-columns:repeat(2,1fr);}.mesas-grid{grid-template-columns:repeat(2,1fr);}.cierre-grid{grid-template-columns:1fr;}}
</style>
</head>
<body>
<div id="launcher">
  <div class="l-mark">La mar sabor peruano</div>
  <div class="l-title">Comandas Digitales</div>
  <p class="l-sub">Elige tu estación</p>
  <div class="l-grid">
    <button class="l-card mesero" onclick="showView('mesero')"><div class="l-icon">📱</div><div class="l-text"><strong>Tomar Pedido</strong><span>Vista mesero — celular</span></div></button>
    <button class="l-card cocina" onclick="showView('cocina')"><div class="l-icon">🍳</div><div class="l-text"><strong>Pantalla Cocina</strong><span>Solo platos — TV cocina</span></div></button>
    <button class="l-card barra" onclick="showView('barra')"><div class="l-icon">🍹</div><div class="l-text"><strong>Pantalla Barra</strong><span>Solo bebidas — TV barra</span></div></button>
    <button class="l-card admin" onclick="showView('admin')"><div class="l-icon">📊</div><div class="l-text"><strong>Panel Admin</strong><span>Cuentas · caja · reportes</span></div></button>
  </div>
  <p class="l-foot">🔥 Firebase — tiempo real entre dispositivos</p>
</div>
<div id="mesero-view" style="display:none">
  <div class="topbar"><button class="topbar-back" onclick="showView('launcher')">← Volver</button><span class="topbar-brand">La mar sabor peruano</span><span class="topbar-role"><span class="conn-dot" id="m-dot"></span><span id="mesero-name-lbl">Mesero</span> <button onclick="cambiarMesero()" style="background:none;border:none;color:inherit;opacity:0.7;font-size:12px;text-decoration:underline;cursor:pointer;margin-left:6px;">cambiar</button></span></div>
  <div id="mesero-body"></div>
  <div class="cart-bar">
    <div class="cart-row1"><div><div class="cart-info-name" id="cart-mesa-lbl">Selecciona una mesa</div><div class="cart-info-sub" id="cart-items-lbl">0 ítems · $0</div></div></div>
    <div class="cart-btns" id="cart-btns"></div>
  </div>
</div>
<div id="cocina-view" style="display:none">
  <div class="topbar"><button class="topbar-back" onclick="showView('launcher')">← Volver</button><span class="topbar-brand">Cocina</span><span class="topbar-role"><span class="conn-dot" id="c-dot"></span>Cocina</span></div>
  <div class="kds-wrap" id="cocina-body"></div>
</div>
<div id="barra-view" style="display:none">
  <div class="topbar barra-top"><button class="topbar-back" onclick="showView('launcher')">← Volver</button><span class="topbar-brand">Barra</span><span class="topbar-role"><span class="conn-dot" id="b-dot"></span>Barra</span></div>
  <div class="kds-wrap" id="barra-body"></div>
</div>
<div id="admin-view" style="display:none">
  <div class="topbar"><button class="topbar-back" onclick="showView('launcher')">← Volver</button><span class="topbar-brand">La mar sabor peruano</span><span class="topbar-role"><span class="conn-dot" id="a-dot"></span>Admin <button onclick="cambiarClaveAdmin()" style="background:none;border:none;color:inherit;opacity:0.7;font-size:12px;text-decoration:underline;cursor:pointer;margin-left:6px;">clave</button><button onclick="cerrarSesionAdmin()" style="background:none;border:none;color:inherit;opacity:0.7;font-size:12px;text-decoration:underline;cursor:pointer;margin-left:6px;">🔒 salir</button></span></div>
  <div id="admin-body"></div>
</div>
<div id="print-overlay"></div>
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-database-compat.js"></script>
<script>
firebase.initializeApp({apiKey:"AIzaSyC_CinndBiTy9oIMqXBbuH2VZblAmxf0yA",authDomain:"lamar-f2ff0.firebaseapp.com",databaseURL:"https://lamar-f2ff0-default-rtdb.firebaseio.com",projectId:"lamar-f2ff0",storageBucket:"lamar-f2ff0.firebasestorage.app",messagingSenderId:"728462802663",appId:"1:728462802663:web:f56c30f703e585c6e2ac42"});
const db=firebase.database();

const BEV_CAT="Bebidas & Cócteles";
const MENU=[
  {cat:"Para Comenzar",items:[{id:"tiradito",name:"Tiradito de Pescado",price:44000},{id:"cev_carretillero",name:"Ceviche Carretillero",price:52000},{id:"cev_mixto",name:"Ceviche Mixto",price:63000},{id:"coctel_camaron",name:"Coctel de Camarón",price:35000},{id:"cev_limeno",name:"Ceviche Limeño",price:81000},{id:"anillos_calamar",name:"Anillos de Calamar",price:49000},{id:"pulpo_vinagreta",name:"Pulpo a la Vinagreta",price:42000}]},
  {cat:"Para Compartir",items:[{id:"huevas_pescado",name:"Huevas de Pescado",price:65000},{id:"bocaditos_bacalao",name:"Bocaditos de Bacalao",price:48000},{id:"canastillas_camaron",name:"Canastillas de Camarón a la Huancaína",price:59000},{id:"langostinos_dinamita",name:"Langostinos Dinamita",price:70000},{id:"mariscada_parrilla",name:"Mariscada a la Parrilla",price:194000}]},
  {cat:"Sopas & Cremas",items:[{id:"sopa_levantamuertos",name:"Sopa Levantamuertos",price:35000},{id:"cazuela_mar_leva",name:"Cazuela Mar de Leva",price:65000},{id:"chupe_camaron",name:"Chupe de Camarón",price:59000},{id:"sopa_casa",name:"Sopa de la Casa",price:16000}]},
  {cat:"Fritos del Mar",items:[{id:"mojarra_roja",name:"Mojarra Roja",price:43000},{id:"mojarra_negra",name:"Mojarra Negra",price:43000},{id:"mojarra_sudada",name:"Mojarra Sudada",price:50000},{id:"robalo_posta",name:"Robalo Posta",price:62000},{id:"posta_sierra",name:"Posta de Sierra",price:59000},{id:"pargo_rojo",name:"Pargo Rojo",price:null,pesoVariable:true},{id:"lebranche",name:"Lebranche",price:null,pesoVariable:true},{id:"sabalo",name:"Sábalo",price:null,pesoVariable:true},{id:"mero",name:"Mero",price:null,pesoVariable:true}]},
  {cat:"Especiales del Mar",items:[{id:"salmon_finas_hierbas",name:"Salmón a las Finas Hierbas",price:70000},{id:"salmon_pina_naranja",name:"Salmón en Piña Naranja",price:73000},{id:"salmon_toscana",name:"Salmón en Salsa Toscana",price:75000},{id:"salmon_huancaina",name:"Salmón a la Huancaína con Camarones",price:81000},{id:"robalo_ajillo",name:"Robalo al Ajillo",price:76000},{id:"robalo_encocado",name:"Robalo Encocado",price:63000},{id:"filete_mar",name:"Filete de Pescado a la Mar",price:73000},{id:"robalo_limon",name:"Robalo al Limón",price:65000},{id:"robalo_al_horno",name:"Robalo al Horno",price:75000},{id:"sierra_encocada",name:"Sierra Encocada",price:65000},{id:"escabeche",name:"Escabeche (Sierra o Barracuda)",price:70000},{id:"langostinos_encocados",name:"Langostinos Encocados",price:65000},{id:"camarones_ajillo",name:"Camarones al Ajillo",price:63000},{id:"langosta",name:"Langosta",price:null,pesoVariable:true},{id:"pulpo_grill",name:"Pulpo al Grill",price:65000},{id:"pulpo_ajillo",name:"Pulpo al Ajillo",price:70000},{id:"pargo_zumo_coco",name:"Pargo en Zumo de Coco",price:null,pesoVariable:true},{id:"pargo_salsa_criolla",name:"Pargo en Salsa Criolla",price:null,pesoVariable:true},{id:"pargo_frito",name:"Pargo Frito",price:null,pesoVariable:true},{id:"pargo_sudado",name:"Pargo Sudado",price:null,pesoVariable:true},{id:"lebranche_zumo_coco",name:"Lebranche en Zumo de Coco",price:null,pesoVariable:true},{id:"lebranche_frito",name:"Lebranche Frito",price:null,pesoVariable:true},{id:"lebranche_sudado",name:"Lebranche Sudado",price:null,pesoVariable:true}]},
  {cat:"Combinados Marinos",items:[{id:"el_tradicional",name:"El Tradicional",price:85000},{id:"el_limeno",name:"El Limeño",price:85000},{id:"el_poseidon",name:"El Poseidón",price:85000},{id:"el_pescador",name:"El Pescador",price:86000}]},
  {cat:"Arroces de la Casa",items:[{id:"risotto_huancaina",name:"Risotto a la Huancaína",price:81000},{id:"arroz_camaron_coco",name:"Arroz Cremoso de Camarón con Coco",price:70000},{id:"arroz_camaron",name:"Arroz de Camarón",price:63000},{id:"risotto_tinta",name:"Risotto en Tinta de Calamar",price:81000},{id:"arroz_chaufa",name:"Arroz Chaufa de Mariscos",price:70000}]},
  {cat:"Pastas",items:[{id:"fetuccini_camaron",name:"Fetuccini con Camarón",price:52000},{id:"fetuccini_tinta",name:"Fetuccini en Tinta de Calamar con Langostinos",price:59000},{id:"linguini_frutos_mar",name:"Linguini Frutos del Mar",price:65000},{id:"fetuccini_huancaina",name:"Fetuccini en Salsa Huancaína",price:65000},{id:"fetuccini_verde",name:"Fetuccini Verde",price:65000}]},
  {cat:"De la Tierra",items:[{id:"baby_beef",name:"Baby Beef",price:65000},{id:"lomo_saltado",name:"Lomo Saltado",price:70000},{id:"lomo_pimienta",name:"Lomo a la Pimienta",price:70000},{id:"mar_y_tierra",name:"Mar y Tierra",price:90000},{id:"pechuga_hierbas",name:"Pechuga Finas Hierbas",price:45000},{id:"pechuga_gratinada",name:"Pechuga Gratinada",price:52000},{id:"pollo_saltado",name:"Pollo Saltado",price:56000}]},
  {cat:"Vegetarianos & Veganos",items:[{id:"risotto_champinones",name:"Risotto Cremoso de Champiñones",price:59000},{id:"arroz_ajonjoli",name:"Arroz de Ajonjolí con Tortilla",price:62000},{id:"boronia_costena",name:"Boronia Costeña",price:49000},{id:"pastas_veganas",name:"Pastas Veganas",price:49000}]},
  {cat:"Adicionales",items:[{id:"salsa_camaron",name:"Salsa de Camarón",price:25000},{id:"salsa_frutos_mar",name:"Salsa Frutos del Mar",price:28000},{id:"porcion_arroz_coco",name:"Porción Arroz con Coco",price:12000},{id:"porcion_patacon",name:"Porción de Patacón",price:8000},{id:"porcion_papas",name:"Porción de Papas a la Francesa",price:14000}]},
  {cat:"Postres",items:[{id:"flan_napolitano",name:"Flan Napolitano",price:22000},{id:"colita_raton",name:"Colita de Ratón con Helado",price:25000},{id:"panacota_maracuya",name:"Panacota de Maracuyá",price:22000},{id:"panacota_frutos_rojos",name:"Panacota Frutos Rojos",price:22000}]},
  {cat:"Bebidas & Cócteles",items:[{id:"limonada_coco",name:"Limonada de Coco",price:16000},{id:"limonada_hierbabuena",name:"Limonada Hierbabuena",price:13000},{id:"limonada_natural",name:"Limonada Natural",price:13000},{id:"limonada_maracumango",name:"Limonada Maracumango",price:16000},{id:"copa_vino",name:"Copa de Vino",price:32000},{id:"margarita_tradicional",name:"Margarita Tradicional",price:35000},{id:"mojito",name:"Mojito",price:27000},{id:"caipirinha",name:"Caipirinha",price:30000},{id:"jarra_sangria",name:"Jarra de Sangría",price:81000},{id:"cuba_libre",name:"Cuba Libre",price:24000},{id:"aguila",name:"Águila Light / Original",price:8000},{id:"corona",name:"Corona",price:13000},{id:"coronita",name:"Coronita",price:9000},{id:"club_colombia",name:"Club Colombia Lata",price:9000},{id:"agua",name:"Agua",price:6000},{id:"stella",name:"Stella",price:13000},{id:"modelo",name:"Modelo",price:16000},{id:"agua_manantial",name:"Agua Manantial",price:10000},{id:"coca_cola",name:"Coca Cola",price:9000},{id:"limonada_pina_hierbabuena",name:"Limonada de Piña, Limón y Hierbabuena",price:15000},{id:"limonada_cerezada",name:"Limonada Cerezada",price:16000},{id:"coca_cola_zero",name:"Coca Cola Zero",price:9000},{id:"bretana",name:"Bretaña",price:9000},{id:"agua_con_gas",name:"Agua con Gas",price:9000},{id:"club_botella",name:"Club Colombia Botella",price:10000},{id:"ginger",name:"Ginger",price:9000},{id:"kola_roman",name:"Kola Román",price:9000},{id:"cuatro",name:"Cuatro",price:9000},{id:"vaso_michelado",name:"Vaso Michelado",price:5000},{id:"miller_light",name:"Miller Light",price:8000}]}
];
const PREP_MIN=60,NUM_MESAS=30;
let selectedTable=null,cart={},currentView="launcher";
let adminPin=null,adminUnlocked=false;
let currentMesero=localStorage.getItem("meseroName")||null;
function loadSettings(){db.ref("settings/adminPin").once("value").then(s=>{adminPin=s.val()||"1234";});}
loadSettings();
let ordersCache=[],inventory={},fbOrderListener=null,fbInvListener=null;
let adminTab="cuentas",detalleMesa=null,editingOrderId=null,editingOrderIds={cocina:[],barra:[]},scheduledTime=null,incluyePropina=true;
function escapeHtml(s){return String(s==null?"":s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
let preciosVar={},especialesCart=[],metodoPago="efectivo",propinaManual=null;
let prevOrderIds=new Set(),prevListoIds=new Set();
let filtroDesde="",filtroHasta="";
let espDest="cocina";
let notaMesa=""; // nota general del mesero para la mesa

// ── BEEP ──
function playBeep(){
  try{const c=new(window.AudioContext||window.webkitAudioContext)();const o=c.createOscillator();const g=c.createGain();o.connect(g);g.connect(c.destination);o.frequency.value=880;g.gain.setValueAtTime(0.5,c.currentTime);g.gain.exponentialRampToValueAtTime(0.001,c.currentTime+0.3);o.start();o.stop(c.currentTime+0.3);setTimeout(()=>{try{const o2=c.createOscillator();const g2=c.createGain();o2.connect(g2);g2.connect(c.destination);o2.frequency.value=1100;g2.gain.setValueAtTime(0.4,c.currentTime);g2.gain.exponentialRampToValueAtTime(0.001,c.currentTime+0.2);o2.start();o2.stop(c.currentTime+0.2);}catch(e){}},350);}catch(e){}}

// ── Helpers ──
function fmtCOP(n){return n==null?"según disp.":"$"+n.toLocaleString("es-CO");}
function minSince(iso){return Math.floor((Date.now()-new Date(iso).getTime())/60000);}
function isBev(id){const g=MENU.find(g=>g.cat===BEV_CAT);return g?!!g.items.find(i=>i.id===id):false;}
function getMeta(id){const item=MENU.flatMap(g=>g.items).find(i=>i.id===id)||null;if(item&&item.price===null&&preciosVar[id]!=null)return{...item,price:preciosVar[id]};return item;}
function getOccupied(){const s=new Set();ordersCache.filter(o=>o.status!=="entregado"&&o.status!=="cancelado").forEach(o=>s.add(o.table));return s;}
function getReadyTables(){const s=new Set();ordersCache.filter(o=>o.status==="listo").forEach(o=>s.add(o.table));return s;}
function getEditables(t){return ordersCache.filter(o=>o.table===t&&(o.status==="pendiente"||o.status==="preparacion"||o.status==="listo"));}
function timerInfo(o){if(o.scheduledTime){return{level:"programado",remaining:null,elapsed:minSince(o.createdAt),prog:o.scheduledTime};}const e=minSince(o.createdAt),r=PREP_MIN-e;return{level:r>15?"ok":r>0?"warn":"late",remaining:r,elapsed:e};}
function fmtTimer(t){if(t.level==="programado")return"🕐 "+t.prog;return t.remaining>0?"Faltan "+t.remaining+" min":"+"+Math.abs(t.remaining)+" min tarde";}
function setDot(id,on){const d=document.getElementById(id);if(d)d.className="conn-dot"+(on?" on":"");}
function showToast(msg,color){const t=document.createElement("div");t.className="toast";t.textContent=msg;if(color)t.style.background=color;document.body.appendChild(t);setTimeout(()=>t.remove(),2500);}
function localDateStr(iso){const d=iso?new Date(iso):new Date();return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0");}
function todayStr(){return localDateStr();}

// ── Firebase ──
function startListeners(onOrders){
  if(fbOrderListener)db.ref("orders").off("value",fbOrderListener);
  if(fbInvListener)db.ref("inventory").off("value",fbInvListener);
  fbOrderListener=db.ref("orders").on("value",snap=>{
    const d=snap.val()||{};
    const newCache=Object.entries(d).filter(([k,o])=>o).map(([k,o])=>({...o,id:k,items:Array.isArray(o.items)?o.items:[]})).sort((a,b)=>new Date(b.createdAt)-new Date(a.createdAt));
    if(currentView==="cocina"||currentView==="barra"){
      newCache.forEach(o=>{if(!prevOrderIds.has(o.id)&&o.status==="pendiente")playBeep();});
    }
    if(currentView==="mesero"){
      newCache.forEach(o=>{
        if(o.status==="listo"&&!prevListoIds.has(o.id)&&o.table===selectedTable){
          showToast("🔔 ¡Pedido listo — Mesa "+o.table+"!","#3f7d52");
        }
      });
    }
    prevOrderIds=new Set(newCache.map(o=>o.id));
    prevListoIds=new Set(newCache.filter(o=>o.status==="listo").map(o=>o.id));
    ordersCache=newCache;
    onOrders();
  });
  db.ref("precios_var").on("value",snap=>{preciosVar=snap.val()||{};if(currentView==="mesero")renderMesero();});
  fbInvListener=db.ref("inventory").on("value",snap=>{inventory=snap.val()||{};if(currentView==="mesero")renderMesero();});
  db.ref(".info/connected").on("value",snap=>{const on=snap.val();["m-dot","c-dot","b-dot","a-dot"].forEach(id=>setDot(id,on));});
}
function stopListeners(){if(fbOrderListener){db.ref("orders").off("value",fbOrderListener);fbOrderListener=null;}if(fbInvListener){db.ref("inventory").off("value",fbInvListener);fbInvListener=null;}}
function getNextFacturaNum(){return new Promise(res=>{db.ref("factura_counter").transaction(cur=>(cur||0)+1,(_,__,snap)=>res(snap.val()));});}

// ── Navegación ──
function showView(v){
  stopListeners();
  ["launcher","mesero-view","cocina-view","barra-view","admin-view"].forEach(id=>document.getElementById(id).style.display="none");
  currentView=v;
  if(v==="launcher"){document.getElementById("launcher").style.display="flex";}
  else if(v==="mesero"){document.getElementById("mesero-view").style.display="block";cart={};selectedTable=null;editingOrderId=null;editingOrderIds={cocina:[],barra:[]};scheduledTime=null;especialesCart=[];if(!currentMesero){renderMeseroLogin();}else{startListeners(renderMesero);}}
  else if(v==="cocina"){document.getElementById("cocina-view").style.display="block";startListeners(renderCocina);}
  else if(v==="barra"){document.getElementById("barra-view").style.display="block";startListeners(renderBarra);}
  else if(v==="admin"){document.getElementById("admin-view").style.display="block";detalleMesa=null;if(!adminUnlocked){renderAdminLock();}else{startListeners(renderAdmin);}}
}

function renderAdminLock(){
  document.getElementById("admin-body").innerHTML=`<div style="max-width:320px;margin:60px auto;text-align:center;">
    <div style="font-size:42px;margin-bottom:10px;">🔒</div>
    <div style="font-size:16px;font-weight:700;color:var(--teal);margin-bottom:16px;">Ingresa la clave de Admin</div>
    <input type="password" inputmode="numeric" id="admin-pin-input" placeholder="Clave" style="border:2px solid var(--gold);border-radius:8px;padding:12px;font-size:18px;text-align:center;width:100%;box-sizing:border-box;margin-bottom:12px;" onkeydown="if(event.key==='Enter')checkAdminPin()"/>
    <button onclick="checkAdminPin()" style="background:#0b2b2e;color:white;padding:11px 20px;border-radius:8px;font-weight:700;font-size:14px;border:none;cursor:pointer;width:100%;">Entrar</button>
  </div>`;
  setTimeout(()=>{const el=document.getElementById("admin-pin-input");if(el)el.focus();},100);
}
function checkAdminPin(){
  const val=document.getElementById("admin-pin-input").value;
  if(adminPin===null){showToast("Cargando, intenta de nuevo","#b3402f");return;}
  if(val===adminPin){adminUnlocked=true;startListeners(renderAdmin);}
  else{showToast("❌ Clave incorrecta","#b3402f");document.getElementById("admin-pin-input").value="";}
}
function cerrarSesionAdmin(){adminUnlocked=false;showView("launcher");}
function cambiarClaveAdmin(){
  const actual=prompt("Ingresa la clave actual para confirmar:");
  if(actual!==adminPin){if(actual!==null)showToast("❌ Clave actual incorrecta","#b3402f");return;}
  const nueva=prompt("Nueva clave de Admin:");
  if(!nueva)return;
  db.ref("settings/adminPin").set(nueva).then(()=>{adminPin=nueva;showToast("✓ Clave actualizada");});
}
function renderMeseroLogin(){
  document.getElementById("mesero-body").innerHTML=`<div style="max-width:320px;margin:60px auto;text-align:center;padding:0 20px;">
    <div style="font-size:42px;margin-bottom:10px;">🧑‍🍳</div>
    <div style="font-size:16px;font-weight:700;color:var(--teal);margin-bottom:16px;">¿Cuál es tu nombre?</div>
    <input type="text" id="mesero-name-input" placeholder="Tu nombre" style="border:2px solid var(--gold);border-radius:8px;padding:12px;font-size:16px;text-align:center;width:100%;box-sizing:border-box;margin-bottom:12px;" onkeydown="if(event.key==='Enter')confirmarMesero()"/>
    <button onclick="confirmarMesero()" style="background:#0b2b2e;color:white;padding:11px 20px;border-radius:8px;font-weight:700;font-size:14px;border:none;cursor:pointer;width:100%;">Continuar</button>
  </div>`;
  const btns=document.getElementById("cart-btns");if(btns)btns.innerHTML="";
  const lbl=document.getElementById("cart-mesa-lbl");if(lbl)lbl.textContent="Selecciona una mesa";
  setTimeout(()=>{const el=document.getElementById("mesero-name-input");if(el)el.focus();},100);
}
function confirmarMesero(){
  const val=document.getElementById("mesero-name-input").value.trim();
  if(!val)return;
  currentMesero=val;
  localStorage.setItem("meseroName",val);
  showView("mesero");
}
function cambiarMesero(){currentMesero=null;localStorage.removeItem("meseroName");showView("mesero");}

// ══ MESERO ══
function normalizeTxt(s){return String(s||"").normalize("NFD").replace(/[\u0300-\u036f]/g,"").toLowerCase();}
function filtrarMenu(q){
  const nq=normalizeTxt(q);
  document.querySelectorAll(".dish-row").forEach(r=>{
    const name=r.getAttribute("data-name")||"";
    r.style.display=(nq===""||name.includes(nq))?"":"none";
  });
  document.querySelectorAll(".cat-title").forEach(cat=>{
    let el=cat.nextElementSibling,hasVisible=false;
    while(el&&!el.classList.contains("cat-title")){
      if(el.classList.contains("dish-row")&&el.style.display!=="none"){hasVisible=true;break;}
      el=el.nextElementSibling;
    }
    cat.style.display=hasVisible?"":"none";
  });
}
function selectTable(n){selectedTable=n;cart={};editingOrderId=null;editingOrderIds={cocina:[],barra:[]};scheduledTime=null;especialesCart=[];notaMesa="";const ed=getEditables(n);if(ed.length>0){ed.forEach(o=>{const tipo=o.type==="barra"?"barra":"cocina";editingOrderIds[tipo].push(o.id);o.items.forEach(it=>{if(cart[it.id])cart[it.id].qty+=it.qty;else cart[it.id]={qty:it.qty,name:it.name,price:it.price||0,note:it.note||"",bev:!!it.bev,especial:!!it.especial};});});editingOrderId=ed[0].id;scheduledTime=ed[0].scheduledTime||null;}renderMesero();}
function addItem(id){const m=getMeta(id);if(!cart[id])cart[id]={qty:0,name:m?m.name:"",price:m?m.price||0:0,note:""};cart[id].qty++;renderMesero();}
function decItem(id){if(!cart[id])return;cart[id].qty--;if(cart[id].qty<=0)delete cart[id];renderMesero();}
function setSchedule(v){scheduledTime=v==="null"?null:v;renderMesero();}
function setCustomTime(v){scheduledTime=v||null;renderMesero();}

function agregarEspecial(){
  const inp=document.getElementById("esp-inp"),cant=document.getElementById("esp-cant");
  if(!inp||!inp.value.trim())return;
  especialesCart.push({nombre:inp.value.trim(),qty:parseInt(cant.value)||1,dest:espDest});
  espDest="cocina";
  renderMesero();
}
function quitarEspecial(idx){especialesCart.splice(idx,1);renderMesero();}

function renderMesero(){
  const lbl=document.getElementById("mesero-name-lbl");if(lbl&&currentMesero)lbl.textContent=currentMesero;
  const occupied=getOccupied(),readyTables=getReadyTables();
  let h='<div class="sec-label">Selecciona la mesa</div>';
  h+='<div class="tbl-legend"><span><i class="lib"></i>Libre</span><span><i class="occ"></i>Con pedido</span><span><i class="rdy"></i>¡Listo!</span></div>';
  h+='<div class="table-grid">';
  for(let i=1;i<=NUM_MESAS;i++){
    const occ=occupied.has(i),rdy=readyTables.has(i),act=selectedTable===i;
    let cls="tbl-btn"+(rdy?" ready":occ?" occupied":"")+(act?" active":"");
    h+=`<button class="${cls}" onclick="selectTable(${i})">${i}<span class="tbl-sub">${rdy?"¡LISTO!":occ?"ocupada":"libre"}</span></button>`;
  }
  h+="</div>";
  if(selectedTable){
    const listos=ordersCache.filter(o=>o.table===selectedTable&&o.status==="listo");
    if(listos.length>0)h+=`<div class="alerta-listo"><div class="alerta-listo-icon">🔔</div><div class="alerta-listo-text"><strong>¡${listos.length} pedido${listos.length>1?"s":""} listo${listos.length>1?"s":""}!</strong><span>Mesa ${selectedTable} — ya puedes recoger</span></div></div>`;
    const HO=[{v:"null",l:"Ahora"},{v:"12:00",l:"12:00"},{v:"12:30",l:"12:30"},{v:"13:00",l:"1:00pm"},{v:"13:30",l:"1:30pm"},{v:"14:00",l:"2:00pm"},{v:"14:30",l:"2:30pm"},{v:"15:00",l:"3:00pm"},{v:"15:30",l:"3:30pm"}];
    h+='<div class="hora-box"><div class="hora-box-title">⏰ ¿Cuándo lo quieren?</div><div class="hora-opts">';
    HO.forEach(o=>{const sel=(scheduledTime===null&&o.v==="null")||(scheduledTime===o.v);h+=`<button class="hora-opt${sel?" sel":""}" onclick="setSchedule('${o.v}')">${o.l}</button>`;});
    h+='</div><div class="hora-custom"><label>Personalizada:</label><input type="time" value="'+(scheduledTime||"")+'" onchange="setCustomTime(this.value)"/></div></div>';
    // Nota general de mesa
    h+='<div class="nota-mesa-box"><div class="nota-mesa-title">📝 Nota para la mesa</div>';
    h+=`<textarea class="nota-mesa-input" rows="2" placeholder="Ej: cliente alérgico a mariscos, mesa VIP, cumpleaños..." oninput="notaMesa=this.value">${notaMesa}</textarea>`;
    h+='</div>';
    if(editingOrderId){
      const order=ordersCache.find(o=>o.id===editingOrderId);
      if(order){
        const hora=new Date(order.createdAt).toLocaleTimeString("es-CO",{hour:"2-digit",minute:"2-digit"});
        h+=`<div class="edit-banner">✏️ Editando Mesa ${selectedTable} <span>Entró: ${hora}</span></div>`;
        h+='<div class="edit-box"><div class="edit-box-head"><span>Ítems del pedido</span><span class="chip '+order.status+'">'+order.status+'</span></div>';
        Object.entries(cart).forEach(([id,c])=>{const m=getMeta(id);const nm=m?m.name:c.name;const pr=m?m.price:c.price;const bev=m?isBev(id):!!c.bev;const esEsp=!m||c.especial;h+=`<div class="edit-item"><div style="flex:1"><div class="edit-item-name">${escapeHtml(nm)}${bev?' <small style="color:var(--barra)">🍹</small>':""}${esEsp?' <small style="color:#8a6a1a;">✨ especial</small>':""}</div><div class="edit-item-price">${pr>0?fmtCOP(pr):"precio pendiente"}</div></div><div class="qty-row"><button onclick="decItem('${id}')">−</button><span>${c.qty}</span><button onclick="addItem('${id}')">+</button></div></div>`;});
        if(Object.keys(cart).length===0)h+='<div style="padding:13px;font-size:13px;color:var(--teal);opacity:0.5;text-align:center;">Sin ítems</div>';
        h+='</div><div class="sec-label">Agregar más</div>';
      }
    } else {h+='<div class="sec-label">Menú</div>';}
    h+='<div class="especial-box"><div class="especial-title">✨ Plato especial (no está en el menú)</div>';
    h+='<div class="especial-row"><input class="especial-input" id="esp-inp" type="text" placeholder="Ej: Trucha, Jarra de limonada..."/><input class="especial-cant" id="esp-cant" type="number" min="1" value="1"/><button class="especial-add-btn" onclick="agregarEspecial()">+</button></div>';
    h+='<div style="display:flex;gap:8px;margin-top:8px;">';
    const estiloC=espDest==="cocina"?"background:var(--deep);color:white;border:2px solid var(--deep);":"background:white;color:var(--teal);border:2px solid var(--line);";
    const estiloB=espDest==="barra"?"background:var(--barra);color:white;border:2px solid var(--barra);":"background:white;color:var(--teal);border:2px solid var(--line);";
    h+='<button onclick="espDest=\'cocina\';renderMesero();" style="flex:1;padding:7px;border-radius:8px;font-weight:700;font-size:13px;'+estiloC+'">🍳 Cocina</button>';
    h+='<button onclick="espDest=\'barra\';renderMesero();" style="flex:1;padding:7px;border-radius:8px;font-weight:700;font-size:13px;'+estiloB+'">🍹 Barra</button>';
    h+='</div></div>';
    especialesCart.forEach((e,idx)=>{
      const destIcon=e.dest==="barra"?"🍹 Barra":"🍳 Cocina";
      h+=`<div class="especial-item"><div><div class="especial-item-name">${e.qty}× ${escapeHtml(e.nombre)} <span style="font-size:11px;font-weight:600;opacity:0.8;">${destIcon}</span></div><div class="especial-item-sub">Precio lo pone el admin al facturar</div></div><button onclick="quitarEspecial(${idx})" style="color:var(--coral-dark);font-size:18px;font-weight:700;">✕</button></div>`;
    });
    h+='<div class="sec-label" style="margin-top:14px;">Buscar en el menú</div>';
    h+='<input type="search" id="menu-search" placeholder="🔍 Ej: pargo, mojito, cazuela…" style="width:100%;box-sizing:border-box;border:2px solid var(--gold);border-radius:10px;padding:11px 14px;font-size:15px;margin-bottom:10px;" oninput="filtrarMenu(this.value)"/>';
    MENU.forEach(group=>{
      const bev=group.cat===BEV_CAT;
      h+=`<div class="cat-title${bev?" bev":""}">${bev?"🍹 ":""}${group.cat}</div>`;
      group.items.forEach(item=>{
        const c=cart[item.id]||{qty:0,note:""};
        if(editingOrderId&&c.qty>0)return;
        const ip=getMeta(item.id)||item,pm=ip.price;
        const stock=inventory[item.id],unl=stock===undefined||stock===null,agotado=!unl&&stock<=0,low=!unl&&stock>0&&stock<=3;
        let badge="";
        if(!unl){if(agotado)badge='<span class="inv-badge out">Agotado</span>';else if(low)badge=`<span class="inv-badge low">Quedan ${stock}</span>`;else badge=`<span class="inv-badge ok">${stock} disp.</span>`;}
        h+=`<div class="dish-row${bev?" bev-dish":""}${agotado?" agotado":""}" data-name="${normalizeTxt(item.name)}"><div style="flex:1"><div class="dish-name">${item.name}${badge}</div><div class="dish-price">${item.pesoVariable?'<span class="precio-var-badge" style="background:#e9f0ea;color:var(--teal);">precio según tamaño</span>':fmtCOP(pm)+(item.price===null&&pm!=null?'<span class="precio-var-badge">precio de hoy</span>':item.price===null&&pm==null?'<span class="precio-var-badge" style="background:#fdeee1;color:var(--late);">sin precio aún</span>':'')}</div>${bev?'<span class="bev-tag">🍹 Va a Barra</span>':""}</div>`;
        if(!editingOrderId&&c.qty>0){h+=`<div class="qty-row"><button onclick="decItem('${item.id}')">−</button><span>${c.qty}</span><button onclick="addItem('${item.id}')">+</button></div>`;}
        else if(agotado){h+='<span style="font-size:12px;color:var(--late);font-weight:700;">Agotado</span>';}
        else{h+=`<button class="dish-add${bev?" bev-add":""}" onclick="addItem('${item.id}')">+</button>`;}
        h+="</div>";
      });
    });
  }
  document.getElementById("mesero-body").innerHTML=h;
  updateCartBar();
}

function updateCartBar(){
  const entries=Object.entries(cart);
  const total=entries.reduce((s,[,c])=>s+(c.price||0)*c.qty,0);
  const count=entries.reduce((s,[,c])=>s+c.qty,0)+especialesCart.reduce((s,e)=>s+e.qty,0);
  const hasBev=entries.some(([id])=>isBev(id));
  const hasFood=entries.some(([id])=>!isBev(id))||especialesCart.length>0;
  document.getElementById("cart-mesa-lbl").textContent=selectedTable?(editingOrderId?"✏️ Editando Mesa "+selectedTable:"Mesa "+selectedTable):"Selecciona una mesa";
  document.getElementById("cart-items-lbl").textContent=count+" ítem"+(count!==1?"s":"")+" · "+fmtCOP(total)+(scheduledTime?" · 🕐 "+scheduledTime:"");
  const btns=document.getElementById("cart-btns");
  if(!selectedTable||count===0){btns.innerHTML='<button class="cbtn" disabled>Enviar</button>';return;}
  if(editingOrderId){btns.innerHTML='<button class="cbtn save" onclick="saveEdit()">Guardar cambios</button><button class="cbtn" style="background:var(--coral-dark);margin-top:8px;" onclick="eliminarMesaCompleta()">🗑 Eliminar mesa completa</button>';return;}
  if(hasBev&&hasFood){btns.innerHTML='<button class="cbtn both" onclick="mostrarResumen()">Ver resumen y enviar</button>';}
  else if(hasBev){btns.innerHTML='<button class="cbtn bev" onclick="mostrarResumen()">Ver resumen y enviar</button>';}
  else{btns.innerHTML='<button class="cbtn food" onclick="mostrarResumen()">Ver resumen y enviar</button>';}
}

function mostrarResumen(){
  const entries=Object.entries(cart);
  if(!selectedTable||(entries.length===0&&especialesCart.length===0))return;
  const total=entries.reduce((s,[,c])=>s+(c.price||0)*c.qty,0);
  const hasBev=entries.some(([id])=>isBev(id));
  const hasFood=entries.some(([id])=>!isBev(id))||especialesCart.length>0;
  let btnCls=hasBev&&hasFood?"both":hasBev?"bev":"food";
  let btnTxt=hasBev&&hasFood?"Enviar a cocina + barra":hasBev?"Enviar a barra 🍹":"Enviar a cocina";
  let h='<div class="modal-overlay" id="resumen-modal" onclick="cerrarResumen(event)">';
  h+='<div class="modal-box">';
  h+='<div class="modal-title">Resumen del pedido <span class="modal-close" onclick="cerrarResumenBtn()">✕</span></div>';
  h+=`<div style="font-size:13px;font-weight:700;color:var(--teal);margin-bottom:12px;">Mesa ${selectedTable}${scheduledTime?" · 🕐 Para las "+scheduledTime:""}</div>`;
  // Ítems del menú
  entries.forEach(([id,c])=>{
    const m=getMeta(id)||{name:c.name,price:c.price};
    const bev=isBev(id);
    h+=`<div class="modal-item"><div style="flex:1"><div class="modal-item-name">${c.qty}× ${escapeHtml(m.name)}${bev?' <small style="color:var(--barra)">🍹</small>':""}</div><div class="modal-item-price">${fmtCOP((m.price||0)*c.qty)}</div></div></div>`;
  });
  // Especiales
  especialesCart.forEach(e=>{
    h+=`<div class="modal-esp"><div class="modal-esp-name">${e.qty}× ${escapeHtml(e.nombre)}</div><div class="modal-esp-sub">Precio lo pone el admin al facturar</div></div>`;
  });
  // Nota de mesa
  if(notaMesa.trim()){
    h+=`<div class="modal-nota">📝 Nota: ${escapeHtml(notaMesa)}</div>`;
  }
  h+='<div class="modal-divider"></div>';
  h+=`<div class="modal-total"><span>Total estimado</span><span>${fmtCOP(total)}</span></div>`;
  h+=`<button class="modal-send-btn ${btnCls}" onclick="sendOrder()">${btnTxt}</button>`;
  h+='</div></div>';
  document.body.insertAdjacentHTML('beforeend', h);
}
function cerrarResumen(e){if(e.target.id==="resumen-modal")cerrarResumenBtn();}
function cerrarResumenBtn(){const m=document.getElementById("resumen-modal");if(m)m.remove();}

async function ajustarInventario(cambios){
  for(const c of cambios){
    const ref=db.ref("inventory/"+c.id);
    await ref.transaction(cur=>{
      if(cur===null)return null;
      return Math.max(0,cur+c.delta);
    });
  }
}
let enviandoPedido=false;
function sendOrder(){
  if(enviandoPedido)return;
  const entries=Object.entries(cart);
  if(!selectedTable||(entries.length===0&&especialesCart.length===0))return;
  enviandoPedido=true;
  const btnEl=document.querySelector(".modal-send-btn");
  if(btnEl){btnEl.disabled=true;btnEl.style.opacity="0.6";btnEl.textContent="Enviando…";}
  const allItems=entries.map(([id,c])=>{const m=getMeta(id);return{id,name:m?m.name:c.name,price:c.price||0,qty:c.qty,note:c.note||"",bev:isBev(id),especial:!!(m&&m.pesoVariable)};});
  especialesCart.forEach(e=>{allItems.push({id:"esp_"+Date.now()+"_"+Math.random().toString(36).slice(2,5),name:e.nombre,price:null,qty:e.qty,note:"",bev:e.dest==="barra",especial:true});});
  const base={table:selectedTable,createdAt:new Date().toISOString(),status:"pendiente",scheduledTime:scheduledTime||null,notaMesa:notaMesa||null,mesero:currentMesero||null};
  const food=allItems.filter(it=>!it.bev),bev=allItems.filter(it=>it.bev);
  const ps=[];
  const idFood="ord_"+Date.now()+"f",idBev="ord_"+(Date.now()+1)+"b";
  if(food.length>0)ps.push(db.ref("orders/"+idFood).set({...base,id:idFood,items:food,type:"cocina"}));
  if(bev.length>0)ps.push(db.ref("orders/"+idBev).set({...base,id:idBev,items:bev,type:"barra"}));
  const cambiosInv=[];
  allItems.forEach(it=>{if(it.id&&!it.especial)cambiosInv.push({id:it.id,delta:-it.qty});});
  await ajustarInventario(cambiosInv);
  Promise.all(ps).then(()=>{cart={};scheduledTime=null;especialesCart=[];notaMesa="";cerrarResumenBtn();showToast("✓ Pedido enviado — Mesa "+selectedTable);renderMesero();}).catch(e=>{showToast("Error al enviar: "+e.message,"#b3402f");}).finally(()=>{enviandoPedido=false;});
}

async function eliminarMesaCompleta(){
  if(!selectedTable)return;
  if(!confirm("¿Eliminar TODO el pedido de la Mesa "+selectedTable+"? Esto cancela cocina y barra por completo. No se puede deshacer."))return;
  const activos=ordersCache.filter(o=>o.table===selectedTable&&o.status!=="entregado"&&o.status!=="cancelado");
  const cambiosInv=[];
  activos.forEach(o=>{(o.items||[]).forEach(it=>cambiosInv.push({id:it.id,delta:it.qty}));});
  if(cambiosInv.length>0)await ajustarInventario(cambiosInv);
  const updates={};
  activos.forEach(o=>{updates["orders/"+o.id+"/status"]="cancelado";});
  db.ref().update(updates).then(()=>{
    showToast("🗑 Mesa "+selectedTable+" eliminada");
    cart={};selectedTable=null;editingOrderId=null;editingOrderIds={cocina:[],barra:[]};scheduledTime=null;especialesCart=[];notaMesa="";
    renderMesero();
  }).catch(e=>{showToast("Error: "+e.message,"#b3402f");});
}
function saveEdit(){
  if(!editingOrderId||enviandoPedido)return;
  const entries=Object.entries(cart);if(entries.length===0&&especialesCart.length===0)return;
  enviandoPedido=true;
  const btnEl=document.querySelector(".cbtn.save");
  if(btnEl){btnEl.disabled=true;btnEl.style.opacity="0.6";btnEl.textContent="Guardando…";}
  let items=entries.map(([id,c])=>{const m=getMeta(id);return{id,name:m?m.name:c.name,price:c.price||0,qty:c.qty,note:c.note||"",bev:m?isBev(id):!!c.bev,especial:m?!!m.pesoVariable:true};});
  especialesCart.forEach(e=>{items.push({id:"esp_"+Date.now()+"_"+Math.random().toString(36).slice(2,5),name:e.nombre,price:null,qty:e.qty,note:"",bev:e.dest==="barra",especial:true});});
  const cocinaItems=items.filter(it=>!it.bev);
  const barraItems=items.filter(it=>it.bev);
  const ps=[];
  const cambiosInv=[];
  const base={table:selectedTable,createdAt:new Date().toISOString(),status:"pendiente",scheduledTime:scheduledTime||null,notaMesa:notaMesa||null,mesero:currentMesero||null};
  const nowUpd={scheduledTime:scheduledTime||null,updatedAt:new Date().toISOString()};
  function aplicar(tipo,itemsTipo,idOffset){
    const ids=editingOrderIds[tipo];
    if(itemsTipo.length>0){
      if(ids.length>0){
        const ordActual=ordersCache.find(o=>o.id===ids[0]);
        const antes={};(ordActual&&ordActual.items||[]).forEach(it=>{antes[it.id]=(antes[it.id]||0)+it.qty;});
        // Si el pedido ya estaba "listo" y ahora tiene algo nuevo o en mayor cantidad, se regresa a pendiente para que lo preparen
        let volverPendiente=false;
        if(ordActual&&ordActual.status==="listo"){
          volverPendiente=itemsTipo.some(it=>it.qty>(antes[it.id]||0));
        }
        // Ajustar inventario por la diferencia (más cantidad = resta stock, menos = lo devuelve)
        const vistos=new Set();
        itemsTipo.forEach(it=>{vistos.add(it.id);const diff=it.qty-(antes[it.id]||0);if(diff!==0)cambiosInv.push({id:it.id,delta:-diff});});
        Object.keys(antes).forEach(id=>{if(!vistos.has(id))cambiosInv.push({id,delta:antes[id]});});
        const upd={...nowUpd,items:itemsTipo};
        if(volverPendiente){upd.status="pendiente";}
        ps.push(db.ref("orders/"+ids[0]).update(upd));
        // Si había pedidos duplicados del mismo tipo (de un bug anterior), se consolidan, se devuelve su inventario y los sobrantes se cancelan
        for(let i=1;i<ids.length;i++){
          const ordDup=ordersCache.find(o=>o.id===ids[i]);
          if(ordDup&&ordDup.items)ordDup.items.forEach(it=>cambiosInv.push({id:it.id,delta:it.qty}));
          ps.push(db.ref("orders/"+ids[i]).update({...nowUpd,status:"cancelado"}));
        }
      }else{
        itemsTipo.forEach(it=>cambiosInv.push({id:it.id,delta:-it.qty}));
        const id="ord_"+(Date.now()+idOffset)+"_"+Math.random().toString(36).slice(2,5);
        ps.push(db.ref("orders/"+id).set({...base,id,items:itemsTipo,type:tipo}));
      }
    }else if(ids.length>0){
      ids.forEach(id=>{
        const ordDup=ordersCache.find(o=>o.id===id);
        if(ordDup&&ordDup.items)ordDup.items.forEach(it=>cambiosInv.push({id:it.id,delta:it.qty}));
        ps.push(db.ref("orders/"+id).update({...nowUpd,status:"cancelado"}));
      });
    }
  }
  aplicar("cocina",cocinaItems,0);
  aplicar("barra",barraItems,1);
  if(cambiosInv.length>0)await ajustarInventario(cambiosInv);
  Promise.all(ps).then(()=>{
    showToast("✓ Pedido actualizado");
    cart={};editingOrderId=null;editingOrderIds={cocina:[],barra:[]};scheduledTime=null;especialesCart=[];
    renderMesero();
  }).catch(e=>{showToast("Error al actualizar: "+e.message,"#b3402f");}).finally(()=>{enviandoPedido=false;});
}

// ══ KDS ══
function renderCocina(){renderKDS("cocina-body",ordersCache.filter(o=>o.status!=="entregado"&&o.status!=="cancelado"&&o.type!=="barra"),false);}
function renderBarra(){renderKDS("barra-body",ordersCache.filter(o=>o.status!=="entregado"&&o.status!=="cancelado"&&o.type==="barra"),true);}

function renderKDS(bodyId,active,isBarra){
  const cols=[{key:"pendiente",label:"Pendiente"},{key:"preparacion",label:isBarra?"Preparando":"En Preparación"},{key:"listo",label:isBarra?"Listo 🍹":"Listo 🔔"}];
  const stats={p:active.filter(o=>o.status==="pendiente").length,pp:active.filter(o=>o.status==="preparacion").length,l:active.filter(o=>o.status==="listo").length,t:active.filter(o=>timerInfo(o).level==="late").length};
  let h='<div class="kds-top"><div class="stats-row">';
  h+=`<div class="stat-pill"><div class="stat-num">${stats.p}</div><div class="stat-lbl">Pendientes</div></div>`;
  h+=`<div class="stat-pill"><div class="stat-num">${stats.pp}</div><div class="stat-lbl">En Prep.</div></div>`;
  h+=`<div class="stat-pill"><div class="stat-num">${stats.l}</div><div class="stat-lbl">Listos</div></div>`;
  h+=`<div class="stat-pill"><div class="stat-num" style="color:${stats.t>0?"var(--late)":"inherit"}">${stats.t}</div><div class="stat-lbl">Retrasados</div></div>`;
  h+='</div>';
  if(!isBarra)h+=`<button class="print-all-btn" onclick="printAllComanadas()">🖨 Imprimir todas</button>`;
  h+=`</div><div class="kanban${isBarra?" two":""}">`;
  cols.forEach(col=>{
    const colOrders=active.filter(o=>o.status===col.key).sort((a,b)=>new Date(a.createdAt)-new Date(b.createdAt));
    h+=`<div><div class="k-col-title">${col.label} <span class="k-count">${colOrders.length}</span></div>`;
    if(colOrders.length===0)h+='<div class="empty-col">Sin órdenes</div>';
    colOrders.forEach(order=>{
      const t=timerInfo(order);
      const hora=new Date(order.createdAt).toLocaleTimeString("es-CO",{hour:"2-digit",minute:"2-digit"});
      h+=`<div class="order-card ${t.level}"><div class="oc-bar"></div>`;
      h+=`<div class="oc-head"><span class="oc-mesa">Mesa ${order.table}</span><span class="oc-timer ${t.level==="programado"?"prog":t.level}">${fmtTimer(t)}</span></div>`;
      if(t.level==="programado")h+=`<div class="oc-prog">🕐 Para las ${order.scheduledTime}</div>`;
      h+=`<div class="oc-meta">Entró hace ${t.elapsed} min · ${hora}</div>`;
      if(order.notaMesa)h+=`<div style="background:#e9f0ea;border-radius:7px;padding:5px 9px;font-size:12px;color:var(--teal);font-weight:700;margin-bottom:6px;">📝 ${escapeHtml(order.notaMesa)}</div>`;
      (order.items||[]).forEach(it=>{h+=`<div class="oc-item"><b>${it.qty}×</b> ${escapeHtml(it.name)}</div>`;if(it.note)h+=`<div class="oc-note">↳ ${escapeHtml(it.note)}</div>`;});
      h+=`<div class="oc-actions">`;
      if(col.key==="pendiente"){h+=`<button class="btn-start" onclick="setStatus('${order.id}','preparacion')">Empezar</button><button class="btn-cancel" onclick="cancelarPedido('${order.id}')">Cancelar</button>`;}
      if(col.key==="preparacion")h+=`<button class="${isBarra?"btn-bev-ready":"btn-ready"}" onclick="setStatus('${order.id}','listo')">Listo</button>`;
      if(col.key==="listo")h+=`<button class="btn-deliver" onclick="setStatus('${order.id}','entregado')">Entregado ✓</button>`;
      h+=`<button class="btn-print-cmd" onclick="printComanda('${order.id}')">🖨</button>`;
      h+='</div></div>';
    });
    h+="</div>";
  });
  h+="</div>";
  document.getElementById(bodyId).innerHTML=h;
}

function setStatus(id,s){db.ref("orders/"+id+"/status").set(s);}
function cancelarPedido(id){
  if(!confirm("¿Cancelar este pedido?"))return;
  const ord=ordersCache.find(o=>o.id===id);
  if(ord&&ord.items)ajustarInventario(ord.items.map(it=>({id:it.id,delta:it.qty})));
  db.ref("orders/"+id+"/status").set("cancelado");
}

// ══ IMPRIMIR ══
function buildComandaHTML(order){
  const hora=new Date(order.createdAt).toLocaleTimeString("es-CO",{hour:"2-digit",minute:"2-digit"});
  const dest=order.type==="barra"?"🍹 BARRA":"🍳 COCINA";
  return `<div style="max-width:320px;margin-bottom:20px;font-family:system-ui,sans-serif;">
    <div style="display:flex;justify-content:space-between;align-items:baseline;border-bottom:2px dashed #000;padding-bottom:7px;margin-bottom:9px;">
      <span style="font-size:28px;font-weight:900;color:#000;">Mesa ${order.table}</span>
      <span style="font-size:13px;font-weight:700;color:#000;">${dest} · ${hora}</span>
    </div>
    ${order.scheduledTime?`<div style="font-weight:800;color:#000;font-size:14px;margin-bottom:8px;">🕐 Para las ${order.scheduledTime}</div>`:""}
    ${order.notaMesa?`<div style="font-size:13px;font-weight:700;color:#000;background:#eee;padding:5px 8px;border-radius:5px;margin-bottom:7px;">📝 ${escapeHtml(order.notaMesa)}</div>`:""}
    ${(order.items||[]).map(it=>`<div style="font-size:16px;padding:5px 0;font-weight:700;color:#000;"><b style="font-size:18px;font-weight:900;">${it.qty}×</b> ${escapeHtml(it.name)}</div>${it.note?`<div style="font-size:12px;font-weight:700;color:#000;padding-left:14px;">↳ ${escapeHtml(it.note)}</div>`:""}`).join("")}
    <div style="font-size:12px;font-weight:700;color:#000;border-top:1px dashed #000;padding-top:6px;margin-top:8px;">La mar sabor peruano · ${new Date().toLocaleTimeString("es-CO",{hour:"2-digit",minute:"2-digit"})}</div>
  </div>`;
}

function doPrint(html){
  const ov=document.getElementById("print-overlay");
  ov.innerHTML=`<div class="no-print-btns" style="margin-bottom:12px;"><button onclick="window.print()" style="background:#0b2b2e;color:white;padding:9px 18px;border-radius:8px;font-weight:700;font-size:14px;border:none;cursor:pointer;margin-right:8px;">🖨 Imprimir</button><button onclick="closePrint()" style="background:#eee;color:#333;padding:9px 18px;border-radius:8px;font-weight:700;font-size:14px;border:none;cursor:pointer;">✕ Cerrar</button></div>${html}`;
  ov.style.display="block";
}
function closePrint(){const ov=document.getElementById("print-overlay");ov.style.display="none";ov.innerHTML="";}
function printComanda(orderId){const order=ordersCache.find(o=>o.id===orderId);if(!order)return;doPrint(buildComandaHTML(order));}
function printAllComanadas(){
  const active=ordersCache.filter(o=>o.status!=="entregado"&&o.status!=="cancelado"&&o.type!=="barra");
  if(active.length===0){showToast("No hay comandas activas");return;}
  doPrint(active.sort((a,b)=>new Date(a.createdAt)-new Date(b.createdAt)).map(o=>`<div style="page-break-after:always;">${buildComandaHTML(o)}</div>`).join(""));
}
function printFactura(){const area=document.getElementById("fac-print");if(!area)return;doPrint('<div style="max-width:420px;margin:0 auto;">'+area.innerHTML+'</div>');}
function reimprimirFactura(key){
  const g=window._historialGrupos&&window._historialGrupos[key];
  if(!g)return;
  const subtotal=g.items.reduce((s,it)=>s+(it.price||0)*it.qty,0);
  const propina=g.propinaCobrada||0;
  const impoconsumo=g.impoconsumoCobrado!=null?g.impoconsumoCobrado:Math.round(subtotal*0.08);
  const total=subtotal+impoconsumo+propina;
  const fecha=new Date(g.createdAt).toLocaleString("es-CO",{day:"2-digit",month:"2-digit",year:"numeric",hour:"2-digit",minute:"2-digit"});
  const pagoLabel=g.metodoPago==="efectivo"?"💵 Efectivo":g.metodoPago==="tarjeta"?"💳 Tarjeta":g.metodoPago==="transferencia"?"📱 Transferencia":"—";
  const numFacTxt=g.facturaNum?String(g.facturaNum).padStart(4,"0"):"—";
  let h='<div class="factura-wrap">';
  h+=`<div class="factura-header"><div class="factura-logo">🐚 La mar sabor peruano</div><div class="factura-sub">calle 7A No 15B-22 · NIT 22.510.390-6 · reslamarsaborperuano@gmail.com</div></div>`;
  h+=`<div style="text-align:center;font-size:11px;font-weight:800;letter-spacing:1px;color:#b3402f;margin-bottom:6px;">— COPIA / REIMPRESIÓN —</div>`;
  h+=`<div class="factura-meta"><span>Mesa ${g.table}</span><span>N° ${numFacTxt}</span><span>${fecha}</span></div>`;
  h+='<table class="fac-table"><thead><tr><th>Ítem</th><th>Cant.</th><th>P. Unit.</th><th>Total</th></tr></thead><tbody>';
  g.items.forEach(it=>{h+=`<tr><td>${escapeHtml(it.name)}</td><td style="text-align:center">${it.qty}</td><td>${fmtCOP(it.price||0)}</td><td>${fmtCOP((it.price||0)*it.qty)}</td></tr>`;});
  h+='</tbody></table><div class="fac-totales">';
  h+=`<div class="fac-row sub"><span>Subtotal</span><span>${fmtCOP(subtotal)}</span></div>`;
  h+=`<div class="fac-row"><span>Impoconsumo (8%)</span><span>${fmtCOP(impoconsumo)}</span></div>`;
  if(propina>0){h+=`<div class="fac-row prop"><span>Propina</span><span>${fmtCOP(propina)}</span></div><div class="fac-row prop-note"><span>La propina es completamente voluntaria</span></div>`;}
  h+=`<div class="fac-row total"><span>TOTAL</span><span>${fmtCOP(total)}</span></div>`;
  h+=`<div class="fac-row" style="margin-top:6px;"><span>Método de pago</span><span>${pagoLabel}</span></div>`;
  h+='</div><div class="factura-thanks">¡Gracias por su visita!</div></div>';
  doPrint('<div style="max-width:420px;margin:0 auto;">'+h+'</div>');
}
function printCierreCaja(total,efectivo,tarjeta,transferencia,cuentas,mesas){
  const fecha=new Date().toLocaleDateString("es-CO",{weekday:"long",day:"2-digit",month:"long",year:"numeric"});
  const hora=new Date().toLocaleTimeString("es-CO",{hour:"2-digit",minute:"2-digit"});
  const row=(lbl,val)=>`<div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid #ddd;font-size:14px;font-weight:700;color:#000;"><span>${lbl}</span><span>${val}</span></div>`;
  doPrint(`<div style="font-family:system-ui,sans-serif;max-width:400px;">
    <h2 style="font-size:20px;text-align:center;margin-bottom:4px;color:#000;">🐚 La mar sabor peruano</h2>
    <p style="text-align:center;font-size:12px;color:#000;margin-bottom:20px;">Cierre de caja · ${fecha} · ${hora}</p>
    ${row("Cuentas cerradas",cuentas)}
    ${row("Mesas atendidas",mesas)}
    ${row("💵 Efectivo","$"+efectivo.toLocaleString("es-CO"))}
    ${row("💳 Tarjeta","$"+tarjeta.toLocaleString("es-CO"))}
    ${row("📱 Transferencia","$"+transferencia.toLocaleString("es-CO"))}
    <div style="display:flex;justify-content:space-between;padding:10px 0;font-size:18px;font-weight:900;color:#000;border-top:3px solid #000;margin-top:10px;"><span>TOTAL DEL DÍA</span><span>$${total.toLocaleString("es-CO")}</span></div>
  </div>`);
}

// ══ ADMIN ══
function renderAdmin(){
  if(detalleMesa!==null){renderDetalleMesa(detalleMesa);return;}
  const orders=ordersCache;
  const hoy=todayStr();
  const ordersHoy=orders.filter(o=>o.createdAt&&localDateStr(o.createdAt)===hoy);
  const totalVentas=orders.reduce((s,o)=>s+o.items.reduce((ss,it)=>ss+(it.price||0)*it.qty,0),0);
  const dishCount={};orders.forEach(o=>o.items.forEach(it=>{dishCount[it.name]=(dishCount[it.name]||0)+it.qty;}));
  const topDishes=Object.entries(dishCount).sort((a,b)=>b[1]-a[1]).slice(0,8);

  let h=`<div class="tabs">
    <button class="tab-btn${adminTab==="cuentas"?" active":""}" onclick="setAdminTab('cuentas')">Cuentas por Mesa</button>
    <button class="tab-btn${adminTab==="caja"?" active":""}" onclick="setAdminTab('caja')">💰 Cierre de Caja</button>
    <button class="tab-btn${adminTab==="resumen"?" active":""}" onclick="setAdminTab('resumen')">Resumen</button>
    <button class="tab-btn${adminTab==="historial"?" active":""}" onclick="setAdminTab('historial')">Historial</button>
    <button class="tab-btn${adminTab==="propinas"?" active":""}" onclick="setAdminTab('propinas')">💰 Propinas</button>
    <button class="tab-btn${adminTab==="precios"?" active":""}" onclick="setAdminTab('precios')">💲 Precios</button>
    <button class="tab-btn${adminTab==="especiales"?" active":""}" onclick="setAdminTab('especiales')">✨ Especiales</button>
    <button class="tab-btn${adminTab==="inventario"?" active":""}" onclick="setAdminTab('inventario')">📦 Inventario</button>
    <button class="reset-btn" onclick="resetOrders()">🗑 Borrar todo</button>
  </div>`;

  if(adminTab==="cuentas"){
    const mesaOrds={};
    orders.filter(o=>o.status!=="entregado"&&o.status!=="cancelado").forEach(o=>{if(!mesaOrds[o.table])mesaOrds[o.table]=[];mesaOrds[o.table].push(o);});
    h+='<div class="mesas-grid">';
    for(let i=1;i<=NUM_MESAS;i++){
      const ords=mesaOrds[i]||[];
      const total=ords.reduce((s,o)=>s+o.items.reduce((ss,it)=>ss+(it.price||0)*it.qty,0),0);
      const count=ords.reduce((s,o)=>s+o.items.reduce((ss,it)=>ss+it.qty,0),0);
      const occ=ords.length>0;
      h+=`<div class="mesa-card ${occ?"ocupada":"libre"}" ${occ?`onclick="verDetalle(${i})"`:""}>`;
      h+=`<div class="mc-head"><span class="mc-num">Mesa ${i}</span><span class="mc-chip ${occ?"ocupada":"libre"}">${occ?"Ocupada":"Libre"}</span></div>`;
      if(occ){h+=`<div class="mc-total">${fmtCOP(total)}</div><div class="mc-info">${count} ítems · toca para ver cuenta</div>`;}
      else{h+='<div style="font-size:12px;color:var(--teal);opacity:0.5;margin-top:3px;">Sin pedidos</div>';}
      h+="</div>";
    }
    h+="</div>";
  }
  else if(adminTab==="caja"){
    const entHoy=ordersHoy.filter(o=>o.status==="entregado");
    const tot=entHoy.reduce((s,o)=>s+o.items.reduce((ss,it)=>ss+(it.price||0)*it.qty,0),0);
    const ef=entHoy.filter(o=>!o.metodoPago||o.metodoPago==="efectivo").reduce((s,o)=>s+o.items.reduce((ss,it)=>ss+(it.price||0)*it.qty,0),0);
    const tar=entHoy.filter(o=>o.metodoPago==="tarjeta").reduce((s,o)=>s+o.items.reduce((ss,it)=>ss+(it.price||0)*it.qty,0),0);
    const tra=entHoy.filter(o=>o.metodoPago==="transferencia").reduce((s,o)=>s+o.items.reduce((ss,it)=>ss+(it.price||0)*it.qty,0),0);
    const mesas=new Set(entHoy.map(o=>o.table)).size;
    h+=`<div style="font-size:14px;font-weight:700;color:var(--teal);margin-bottom:16px;">📅 ${new Date().toLocaleDateString("es-CO",{weekday:"long",day:"2-digit",month:"long",year:"numeric"})}</div>`;
    h+='<div class="cierre-grid">';
    h+=`<div class="cierre-card gran-total"><div class="num">${fmtCOP(tot)}</div><div class="lbl">Total del día</div></div>`;
    h+=`<div class="cierre-card"><div class="num">${entHoy.length}</div><div class="lbl">Cuentas cerradas</div></div>`;
    h+=`<div class="cierre-card"><div class="num">${mesas}</div><div class="lbl">Mesas atendidas</div></div>`;
    h+=`<div class="cierre-card"><div class="num">${fmtCOP(ef)}</div><div class="lbl">💵 Efectivo</div></div>`;
    h+=`<div class="cierre-card"><div class="num">${fmtCOP(tar)}</div><div class="lbl">💳 Tarjeta</div></div>`;
    h+=`<div class="cierre-card"><div class="num">${fmtCOP(tra)}</div><div class="lbl">📱 Transferencia</div></div>`;
    h+='</div>';
    h+=`<button class="cierre-btn" onclick="printCierreCaja(${tot},${ef},${tar},${tra},${entHoy.length},${mesas})">🖨 Imprimir cierre de caja</button>`;
    h+=`<button class="cierre-btn" style="background:var(--teal);margin-top:8px;" onclick="exportarCierreCSV(${tot},${ef},${tar},${tra},${entHoy.length},${mesas})">📥 Exportar CSV</button>`;
  }
  else if(adminTab==="resumen"){
    h+=`<div class="a-grid">
      <div class="a-card"><div class="a-num">${orders.length}</div><div class="a-lbl">Pedidos totales</div></div>
      <div class="a-card"><div class="a-num">${fmtCOP(totalVentas)}</div><div class="a-lbl">Ventas acumuladas</div></div>
      <div class="a-card"><div class="a-num">${orders.filter(o=>o.status!=="entregado"&&o.status!=="cancelado").length}</div><div class="a-lbl">Pedidos activos</div></div>
      <div class="a-card"><div class="a-num">${orders.filter(o=>o.status==="cancelado").length}</div><div class="a-lbl">Cancelados</div></div>
    </div>`;
    h+=`<div class="a-title">Platos más pedidos</div>`;
    h+='<table><thead><tr><th>Plato</th><th>Cantidad</th></tr></thead><tbody>';
    if(topDishes.length===0)h+='<tr><td colspan="2" style="text-align:center;opacity:0.5">Sin pedidos aún</td></tr>';
    topDishes.forEach(([n,q])=>{h+=`<tr><td>${n}</td><td>${q}</td></tr>`;});
    h+='</tbody></table>';
  }
  else if(adminTab==="historial"){
    const desde=filtroDesde||todayStr(),hasta=filtroHasta||todayStr();
    const filtradas=orders.filter(o=>{const d=o.createdAt?localDateStr(o.createdAt):"";return d>=desde&&d<=hasta;});
    const totFiltro=filtradas.reduce((s,o)=>s+o.items.reduce((ss,it)=>ss+(it.price||0)*it.qty,0),0);
    h+='<div class="filtro-fecha">';
    h+=`<label style="font-size:13px;font-weight:600;">Desde:</label><input type="date" id="f-desde" value="${desde}"/>`;
    h+=`<label style="font-size:13px;font-weight:600;">Hasta:</label><input type="date" id="f-hasta" value="${hasta}"/>`;
    h+=`<button onclick="aplicarFiltro()">Filtrar</button><button onclick="exportarHistorialCSV()" style="margin-left:8px;">📥 Exportar CSV</button></div>`;
    // Agrupar cocina + barra (y rondas pedidas en momentos distintos) de la misma cuenta:
    // 1) si ya se cerró con el sistema nuevo, todos comparten el mismo updatedAt exacto
    // 2) si es una cuenta vieja cerrada antes de eso, comparten el mismo subtotal/propina/pago cobrado
    // 3) si nunca se ha cerrado, se agrupa por mesa+hora de creación (rondas del mismo envío)
    const grupos={};
    filtradas.forEach(o=>{
      let key;
      if(o.updatedAt)key=o.table+"|u|"+o.updatedAt;
      else if(o.subtotalCobrado!=null)key=o.table+"|c|"+o.subtotalCobrado+"|"+(o.propinaCobrada||0)+"|"+(o.metodoPago||"");
      else key=o.table+"|t|"+o.createdAt;
      if(!grupos[key])grupos[key]={key,table:o.table,createdAt:o.createdAt,scheduledTime:o.scheduledTime,items:[],metodoPago:o.metodoPago,propinaCobrada:o.propinaCobrada||0,impoconsumoCobrado:o.impoconsumoCobrado!=null?o.impoconsumoCobrado:null,facturaNum:o.facturaNum||null,mesero:o.mesero||null,statuses:new Set()};
      grupos[key].items.push(...o.items);
      grupos[key].statuses.add(o.status);
      if(new Date(o.createdAt)<new Date(grupos[key].createdAt))grupos[key].createdAt=o.createdAt;
      if(o.metodoPago)grupos[key].metodoPago=o.metodoPago;
      if(o.facturaNum)grupos[key].facturaNum=o.facturaNum;
      if(o.mesero&&!grupos[key].mesero)grupos[key].mesero=o.mesero;
    });
    window._historialGrupos=grupos;
    const filas=Object.values(grupos).sort((a,b)=>new Date(b.createdAt)-new Date(a.createdAt));
    h+=`<div style="font-size:14px;font-weight:700;color:var(--teal);margin-bottom:12px;">Total: ${fmtCOP(totFiltro)} · ${filas.length} cuentas</div>`;
    h+='<table><thead><tr><th>Mesa</th><th>Mesero</th><th>Fecha/Hora</th><th>Platos</th><th>Total</th><th>Pago</th><th>Estado</th><th></th></tr></thead><tbody>';
    if(filas.length===0)h+='<tr><td colspan="8" style="text-align:center;opacity:0.5">Sin pedidos en este período</td></tr>';
    filas.forEach(g=>{
      const tot=g.items.reduce((s,it)=>s+(it.price||0)*it.qty,0);
      const fecha=new Date(g.createdAt).toLocaleString("es-CO",{day:"2-digit",month:"2-digit",hour:"2-digit",minute:"2-digit"});
      const estado=g.statuses.has("entregado")&&g.statuses.size===1?"entregado":g.statuses.has("cancelado")&&g.statuses.size===1?"cancelado":Array.from(g.statuses).join(" / ");
      const puedeImprimir=g.statuses.has("entregado");
      const impo=g.impoconsumoCobrado!=null?g.impoconsumoCobrado:Math.round(tot*0.08);
      h+=`<tr><td>Mesa ${g.table}</td><td>${escapeHtml(g.mesero||"—")}</td><td>${fecha}${g.scheduledTime?` <b style="color:var(--gold)">→${g.scheduledTime}</b>`:""}</td><td>${g.items.map(it=>it.qty+"× "+escapeHtml(it.name)).join(", ")}</td><td>${fmtCOP(tot+impo+(g.propinaCobrada||0))}</td><td>${g.metodoPago||"—"}</td><td><span class="chip ${estado}">${estado}</span></td><td>${puedeImprimir?`<button class="especial-add-btn" onclick="reimprimirFactura('${g.key}')">🖨 Factura</button>`:""}</td></tr>`;
    });
    h+='</tbody></table>';
    // Resumen de bebidas vendidas en el período (incluye especiales de barra escritos a mano)
    const bebidasVendidas={};
    filtradas.forEach(o=>{o.items.forEach(it=>{if(it.bev){if(!bebidasVendidas[it.name])bebidasVendidas[it.name]={qty:0,especial:false};bebidasVendidas[it.name].qty+=it.qty;if(it.id&&it.id.startsWith("esp_"))bebidasVendidas[it.name].especial=true;}});});
    const listaBeb=Object.entries(bebidasVendidas).sort((a,b)=>b[1].qty-a[1].qty);
    const totalBeb=listaBeb.reduce((s,[,v])=>s+v.qty,0);
    h+=`<div class="a-title" style="margin-top:24px;">🍹 Bebidas vendidas en este período (${totalBeb} en total)</div>`;
    h+='<table><thead><tr><th>Bebida</th><th>Cantidad</th></tr></thead><tbody>';
    if(listaBeb.length===0)h+='<tr><td colspan="2" style="text-align:center;opacity:0.5">Sin bebidas vendidas en este período</td></tr>';
    listaBeb.forEach(([name,v])=>{h+=`<tr><td>${escapeHtml(name)}${v.especial?' <span style="font-size:10px;background:#fdf3da;color:#8a6a1a;padding:1px 6px;border-radius:8px;font-weight:700;">especial</span>':''}</td><td>${v.qty}</td></tr>`;});
    h+='</tbody></table>';
  }
  else if(adminTab==="precios"){
    const sinPrecio=MENU.flatMap(g=>g.items).filter(i=>i.price===null&&!i.pesoVariable);
    h+='<p style="font-size:13px;color:var(--teal);opacity:0.7;margin-bottom:14px;">Platos sin precio fijo. Se guardan en Firebase y los meseros los ven al instante.</p>';
    h+='<form onsubmit="savePreciosVar(event)"><table class="inv-table"><thead><tr><th>Plato</th><th>Precio hoy</th><th>Estado</th></tr></thead><tbody>';
    sinPrecio.forEach(item=>{const cur=preciosVar[item.id],val=cur!=null?cur:"";const estado=val===""?'<span style="color:var(--late);font-weight:700;">Sin precio</span>':`<span style="color:var(--ok);font-weight:700;">${fmtCOP(val)}</span>`;h+=`<tr><td>${item.name}</td><td><input type="number" min="0" max="9999999" name="${item.id}" value="${val}" placeholder="Ej: 55000"/></td><td>${estado}</td></tr>`;});
    h+='</tbody></table><button type="submit" class="inv-save-btn" style="background:var(--gold);">💾 Guardar precios</button></form>';
  }
  else if(adminTab==="especiales"){
    const pendientes=[];
    orders.filter(o=>o.status!=="entregado"&&o.status!=="cancelado").forEach(o=>{
      o.items.forEach((it,idx)=>{
        const esEspecial=it.especial||(it.id&&it.id.startsWith("esp_"));
        const sinPrecio=it.price==null||it.price===0;
        if(esEspecial&&sinPrecio){pendientes.push({orderId:o.id,itemId:it.id,mesa:o.table,name:it.name,qty:it.qty,dest:o.type==="barra"?"🍹":"🍳"});}
      });
    });
    h+='<p style="font-size:13px;color:var(--teal);opacity:0.7;margin-bottom:14px;">Platos escritos por el mesero que no están en el menú. Ponles precio aquí y se refleja de inmediato en la cuenta de la mesa.</p>';
    h+='<table class="inv-table"><thead><tr><th>Mesa</th><th>Producto</th><th>Cant.</th><th>Precio unit.</th><th></th></tr></thead><tbody>';
    if(pendientes.length===0)h+='<tr><td colspan="5" style="text-align:center;opacity:0.5">No hay platos especiales pendientes de precio</td></tr>';
    pendientes.forEach((p,i)=>{
      h+=`<tr><td>Mesa ${p.mesa} ${p.dest}</td><td>${escapeHtml(p.name)}</td><td style="text-align:center">${p.qty}</td><td><input type="number" min="0" id="esp-price-${i}" placeholder="Ej: 25000" style="border:2px solid var(--gold);border-radius:6px;padding:5px 8px;font-size:13px;width:110px;"/></td><td><button class="especial-add-btn" onclick="guardarPrecioEspecial('${p.orderId}','${p.itemId}','esp-price-${i}')">💾 Guardar</button></td></tr>`;
    });
    h+='</tbody></table>';
  }
  else if(adminTab==="propinas"){
    const hoy=todayStr();
    const desde=filtroDesde||hoy,hasta=filtroHasta||hoy;
    const conPropina=ordersCache.filter(o=>{
      const d=o.createdAt?localDateStr(o.createdAt):"";
      return d>=desde&&d<=hasta&&o.propinaCobrada&&o.propinaCobrada>0&&o.status==="entregado";
    });
    // Agrupar por mesa (una propina por mesa, no por pedido)
    const mesasPropina={};
    conPropina.forEach(o=>{
      if(!mesasPropina[o.table+"_"+localDateStr(o.createdAt)]){
        mesasPropina[o.table+"_"+localDateStr(o.createdAt)]={
          mesa:o.table,
          fecha:new Date(o.createdAt).toLocaleString("es-CO",{day:"2-digit",month:"2-digit",hour:"2-digit",minute:"2-digit"}),
          propina:o.propinaCobrada,
          subtotal:o.subtotalCobrado||0,
          pago:o.metodoPago||"—"
        };
      }
    });
    const listaPropinas=Object.values(mesasPropina).sort((a,b)=>b.fecha.localeCompare(a.fecha));
    const totalPropinas=listaPropinas.reduce((s,p)=>s+p.propina,0);
    h+='<div class="filtro-fecha">';
    h+=`<label style="font-size:13px;font-weight:600;">Desde:</label><input type="date" id="f-desde" value="${desde}"/>`;
    h+=`<label style="font-size:13px;font-weight:600;">Hasta:</label><input type="date" id="f-hasta" value="${hasta}"/>`;
    h+=`<button onclick="aplicarFiltro()">Filtrar</button></div>`;
    h+=`<div class="a-grid" style="grid-template-columns:repeat(3,1fr);">
      <div class="a-card" style="border-color:var(--gold)"><div class="a-num" style="color:var(--gold)">${fmtCOP(totalPropinas)}</div><div class="a-lbl">Total propinas</div></div>
      <div class="a-card"><div class="a-num">${listaPropinas.length}</div><div class="a-lbl">Cuentas con propina</div></div>
      <div class="a-card"><div class="a-num">${listaPropinas.length>0?fmtCOP(Math.round(totalPropinas/listaPropinas.length)):"$0"}</div><div class="a-lbl">Promedio por mesa</div></div>
    </div>`;
    h+='<table><thead><tr><th>Mesa</th><th>Fecha</th><th>Subtotal</th><th>Propina (10%)</th><th>Pago</th></tr></thead><tbody>';
    if(listaPropinas.length===0)h+='<tr><td colspan="5" style="text-align:center;opacity:0.5">No hay propinas en este período</td></tr>';
    listaPropinas.forEach(p=>{
      h+=`<tr><td>Mesa ${p.mesa}</td><td>${p.fecha}</td><td>${fmtCOP(p.subtotal)}</td><td style="color:var(--gold);font-weight:700;">${fmtCOP(p.propina)}</td><td>${p.pago}</td></tr>`;
    });
    h+='</tbody></table>';
  }
  else if(adminTab==="inventario"){
    h+='<div class="inv-wrap"><p style="font-size:13px;color:var(--teal);opacity:0.7;margin-bottom:14px;">Vacío = ilimitado.</p><form onsubmit="saveInventory(event)">';
    MENU.forEach(group=>{
      h+=`<div class="inv-cat-title">${group.cat}</div>`;
      h+='<table class="inv-table"><thead><tr><th>Plato</th><th>Stock</th><th>Estado</th></tr></thead><tbody>';
      group.items.forEach(item=>{const cur=inventory[item.id],val=cur!=null?cur:"";const estado=val===""?"∞ Ilimitado":val<=0?'<span style="color:var(--late);font-weight:700;">Agotado</span>':val<=3?`<span style="color:var(--gold);font-weight:700;">Poco (${val})</span>`:`<span style="color:var(--ok);font-weight:700;">OK (${val})</span>`;h+=`<tr><td>${item.name}</td><td><input type="number" min="0" max="999" name="${item.id}" value="${val}" placeholder="∞"/></td><td>${estado}</td></tr>`;});
      h+='</tbody></table>';
    });
    h+='<button type="submit" class="inv-save-btn">💾 Guardar inventario</button></form></div>';
  }
  document.getElementById("admin-body").innerHTML=h;
}

function aplicarFiltro(){filtroDesde=document.getElementById("f-desde")?document.getElementById("f-desde").value:"";filtroHasta=document.getElementById("f-hasta")?document.getElementById("f-hasta").value:"";renderAdmin();}
function setAdminTab(t){adminTab=t;detalleMesa=null;renderAdmin();}
async function verDetalle(mesa){
  detalleMesa=mesa;incluyePropina=true;propinaManual=null;metodoPago="efectivo";
  if(!window._preciosTemp)window._preciosTemp={};
  const snapFac=await db.ref("factura_counter").once("value");
  window._numFacPreview=(snapFac.val()||0)+1;
  renderDetalleMesa(mesa);
}
function cerrarDetalle(){detalleMesa=null;window._preciosTemp={};renderAdmin();}
function togglePropina(){incluyePropina=!incluyePropina;if(!incluyePropina)propinaManual=null;renderDetalleMesa(detalleMesa);}
function setMetodoPago(m){metodoPago=m;renderDetalleMesa(detalleMesa);}
function setPropinaMonto(val){
  propinaManual=val===""?0:(parseInt(val)||0);
  renderDetalleMesa(detalleMesa);
  const el=document.getElementById("propina-monto-input");
  if(el){el.focus();const p=String(el.value).length;el.setSelectionRange(p,p);}
}

function renderDetalleMesa(mesa){
  const mesaOrds=ordersCache.filter(o=>o.table===mesa&&o.status!=="entregado"&&o.status!=="cancelado").sort((a,b)=>new Date(a.createdAt)-new Date(b.createdAt));
  if(!window._preciosTemp)window._preciosTemp={};
  const subtotal=(()=>{let total=0;mesaOrds.forEach(o=>{o.items.forEach(it=>{if(it.price!=null&&it.price>0){total+=it.price*it.qty;}else{const key=it.id;total+=(window._preciosTemp[key]?parseInt(window._preciosTemp[key])||0:0)*it.qty;}});});return total;})();
  const propina=incluyePropina?(propinaManual!=null?propinaManual:Math.round(subtotal*0.1)):0;
  const impoconsumo=Math.round(subtotal*0.08);
  const total=subtotal+impoconsumo+propina;
  const ahora=new Date().toLocaleString("es-CO",{day:"2-digit",month:"2-digit",year:"numeric",hour:"2-digit",minute:"2-digit"});
  const foodMap={},bevMap={};
  mesaOrds.forEach(o=>{const map=o.type==="barra"?bevMap:foodMap;o.items.forEach(it=>{const key=it.id;if(!map[key])map[key]={id:it.id,name:it.name,price:it.price||0,qty:0,sinPrecio:it.price==null||it.price===0};map[key].qty+=it.qty;});});
  const foodItems=Object.values(foodMap),bevItems=Object.values(bevMap);
  const numFac=window._numFacPreview||1;
  const pagoLabel=metodoPago==="efectivo"?"💵 Efectivo":metodoPago==="tarjeta"?"💳 Tarjeta":"📱 Transferencia";

  let h=`<div class="detalle-back" onclick="cerrarDetalle()">← Volver a mesas</div>`;
  const meseroMesa=mesaOrds.find(o=>o.mesero)?.mesero;
  if(meseroMesa)h+=`<div style="font-size:13px;font-weight:700;color:var(--teal);margin-bottom:8px;">🧑‍🍳 Atendida por: ${escapeHtml(meseroMesa)}</div>`;
  h+=`<div style="margin-bottom:10px;"><div style="font-size:12px;font-weight:700;color:var(--teal);margin-bottom:6px;">MÉTODO DE PAGO</div><div class="pago-selector">`;
  ["efectivo","tarjeta","transferencia"].forEach(m=>{h+=`<button class="pago-btn${metodoPago===m?" active":""}" onclick="setMetodoPago('${m}')">${m==="efectivo"?"💵 Efectivo":m==="tarjeta"?"💳 Tarjeta":"📱 Transferencia"}</button>`;});
  h+='</div></div>';
  h+=`<div class="propina-toggle" onclick="togglePropina()"><input type="checkbox" ${incluyePropina?"checked":""} onclick="event.stopPropagation();togglePropina()"/><label>¿El cliente dejó propina?</label></div>`;
  if(incluyePropina){
    const sugerida=Math.round(subtotal*0.1);
    h+=`<div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin:2px 0 12px;padding-left:2px;">
      <span style="font-size:13px;font-weight:700;color:var(--teal);">¿Cuánto dejó?</span>
      <input type="number" min="0" id="propina-monto-input" value="${propinaManual!=null?propinaManual:sugerida}" oninput="setPropinaMonto(this.value)" style="border:2px solid var(--gold);border-radius:6px;padding:5px 9px;font-size:13px;width:120px;"/>
      <button onclick="event.stopPropagation();setPropinaMonto('${sugerida}')" style="font-size:11px;color:var(--teal);text-decoration:underline;">usar 10% sugerido (${fmtCOP(sugerida)})</button>
    </div>`;
  }
  h+=`<div class="num-fac-row">Factura N° ${String(numFac).padStart(4,"0")}</div>`;

  h+='<div id="fac-print"><div class="factura-wrap">';
  h+=`<div class="factura-header"><div class="factura-logo">🐚 La mar sabor peruano</div><div class="factura-sub">calle 7A No 15B-22 · NIT 22.510.390-6 · reslamarsaborperuano@gmail.com</div></div>`;
  h+=`<div class="factura-meta"><span>Mesa ${mesa}</span><span>N° ${String(numFac).padStart(4,"0")}</span><span>${ahora}</span></div>`;
  h+='<table class="fac-table"><thead><tr><th>Ítem</th><th>Cant.</th><th>P. Unit.</th><th>Total</th></tr></thead><tbody>';
  const renderItemRow=(it)=>{
    const key=it.id;
    // Mostrar campo editable si: precio es null, 0, o es un especial
    const needsPrice=it.sinPrecio||it.especial||(it.price===null)||(it.price===0&&it.id&&it.id.startsWith("esp_"));
    const pf=needsPrice?(window._preciosTemp[key]||0):it.price;
    if(needsPrice){
      const label=it.especial?'especial':'según peso';
      return `<tr><td>${escapeHtml(it.name)} <span style="font-size:10px;background:#fdf3da;color:#8a6a1a;padding:1px 6px;border-radius:8px;font-weight:700;">${label}</span></td><td style="text-align:center">${it.qty}</td><td><input type="number" min="0" id="precio-temp-${key}" placeholder="$ precio" value="${window._preciosTemp[key]||""}" style="border:2px solid var(--gold);border-radius:6px;padding:4px 7px;font-size:13px;width:100px;" oninput="setPrecioTemp('${key}',this.value)"/></td><td style="font-weight:700;">${pf>0?fmtCOP(pf*it.qty):"—"}</td></tr>`;
    }
    return `<tr><td>${escapeHtml(it.name)}</td><td style="text-align:center">${it.qty}</td><td>${fmtCOP(it.price)}</td><td>${fmtCOP(it.price*it.qty)}</td></tr>`;
  };
  if(foodItems.length>0){h+='<tr class="fac-cat-row"><td colspan="4">🍽 Cocina</td></tr>';foodItems.forEach(it=>{h+=renderItemRow(it);});}
  if(bevItems.length>0){h+='<tr class="fac-cat-row"><td colspan="4">🍹 Barra</td></tr>';bevItems.forEach(it=>{h+=renderItemRow(it);});}
  if(foodItems.length===0&&bevItems.length===0)h+='<tr><td colspan="4" style="text-align:center;opacity:0.5">Sin pedidos activos</td></tr>';
  h+='</tbody></table><div class="fac-totales">';
  h+=`<div class="fac-row sub"><span>Subtotal</span><span>${fmtCOP(subtotal)}</span></div>`;
  h+=`<div class="fac-row"><span>Impoconsumo (8%)</span><span>${fmtCOP(impoconsumo)}</span></div>`;
  if(incluyePropina){h+=`<div class="fac-row prop"><span>Propina</span><span>${fmtCOP(propina)}</span></div><div class="fac-row prop-note"><span>La propina es completamente voluntaria</span></div>`;}
  h+=`<div class="fac-row total"><span>TOTAL</span><span>${fmtCOP(total)}</span></div>`;
  h+=`<div class="fac-row" style="margin-top:6px;"><span>Método de pago</span><span>${pagoLabel}</span></div>`;
  h+='</div>';
  h+=`<div class="fac-footer"><strong>¡Gracias por visitarnos!</strong><span>Esperamos verte pronto · La mar sabor peruano</span></div>`;
  h+='</div></div>';
  // Preview visible de la factura en pantalla
  h+=`<div style="background:white;border-radius:12px;border:1px solid var(--line);padding:18px;max-width:500px;margin:0 auto 14px;">
    <div style="text-align:center;border-bottom:2px dashed #000;padding-bottom:12px;margin-bottom:12px;">
      <div style="font-size:20px;font-weight:800;">🐚 La mar sabor peruano</div>
      <div style="font-size:11px;color:#555;margin-top:3px;">calle 7A No 15B-22 · NIT 22.510.390-6</div>
    </div>
    <div style="display:flex;justify-content:space-between;font-size:12px;font-weight:700;margin-bottom:12px;flex-wrap:wrap;gap:4px;">
      <span>Mesa ${mesa}</span><span>N° ${String(numFac).padStart(4,"0")}</span><span>${ahora}</span>
    </div>
    <div style="font-size:13px;border-bottom:1px dashed #ccc;padding-bottom:8px;margin-bottom:8px;">`;
  if(foodItems.length>0){
    h+=`<div style="font-size:11px;font-weight:800;text-transform:uppercase;color:#555;margin-bottom:6px;">🍽 Cocina</div>`;
    foodItems.forEach(it=>{
      if(it.sinPrecio){const key=it.id;const pf=window._preciosTemp&&window._preciosTemp[key]?window._preciosTemp[key]:0;h+=`<div style="display:flex;justify-content:space-between;padding:3px 0;"><span>${it.qty}× ${escapeHtml(it.name)}</span><span>${pf>0?fmtCOP(pf*it.qty):"—"}</span></div>`;}
      else{h+=`<div style="display:flex;justify-content:space-between;padding:3px 0;"><span>${it.qty}× ${escapeHtml(it.name)}</span><span>${fmtCOP(it.price*it.qty)}</span></div>`;}
    });
  }
  if(bevItems.length>0){
    h+=`<div style="font-size:11px;font-weight:800;text-transform:uppercase;color:#555;margin:8px 0 6px;">🍹 Barra</div>`;
    bevItems.forEach(it=>{
      if(it.sinPrecio){const key=it.id;const pf=window._preciosTemp&&window._preciosTemp[key]?window._preciosTemp[key]:0;h+=`<div style="display:flex;justify-content:space-between;padding:3px 0;"><span>${it.qty}× ${escapeHtml(it.name)}</span><span>${pf>0?fmtCOP(pf*it.qty):"—"}</span></div>`;}
      else{h+=`<div style="display:flex;justify-content:space-between;padding:3px 0;"><span>${it.qty}× ${escapeHtml(it.name)}</span><span>${fmtCOP(it.price*it.qty)}</span></div>`;}
    });
  }
  h+=`</div>
    <div style="display:flex;justify-content:space-between;font-size:13px;font-weight:700;padding:3px 0;"><span>Subtotal</span><span>${fmtCOP(subtotal)}</span></div>
    <div style="display:flex;justify-content:space-between;font-size:13px;font-weight:700;padding:3px 0;"><span>Impoconsumo (8%)</span><span>${fmtCOP(impoconsumo)}</span></div>`;
  if(incluyePropina)h+=`<div style="display:flex;justify-content:space-between;font-size:13px;font-weight:700;padding:3px 0;"><span>Propina</span><span>${fmtCOP(propina)}</span></div>`;
  h+=`<div style="display:flex;justify-content:space-between;font-size:18px;font-weight:900;border-top:2px solid #000;margin-top:8px;padding-top:8px;"><span>TOTAL</span><span>${fmtCOP(total)}</span></div>
    <div style="font-size:12px;font-weight:700;margin-top:6px;"><span>Pago: </span><span>${pagoLabel}</span></div>
  </div>`;

  h+=`<div class="print-actions">
    <button class="btn-print-fac" onclick="cerrarMesa(${mesa},'${metodoPago}')">✅ Cerrar mesa</button>
    <button class="btn-print-fac" style="background:var(--teal);" onclick="printFactura()">🖨 Imprimir factura</button>
    <button class="btn-volver" onclick="cerrarDetalle()">← Volver</button>
  </div>`;
  document.getElementById("admin-body").innerHTML=h;
}

async function cerrarMesa(mesa,pago){
  if(!confirm("¿Cerrar la mesa "+mesa+"? Esto marca la cuenta como pagada y ya no va a aparecer en Cuentas por Mesa.")) return;
  const numFac=await getNextFacturaNum();
  const mesaOrds=ordersCache.filter(o=>o.table===mesa&&o.status!=="entregado"&&o.status!=="cancelado");
  // Calcular subtotal y propina para guardar
  if(!window._preciosTemp)window._preciosTemp={};
  const subtotalMesa=mesaOrds.reduce((s,o)=>s+o.items.reduce((ss,it)=>{
    const p=it.price>0?it.price:(window._preciosTemp[it.id]||0);
    return ss+p*it.qty;
  },0),0);
  const propinaMesa=incluyePropina?(propinaManual!=null?propinaManual:Math.round(subtotalMesa*0.1)):0;
  const impoconsumoMesa=Math.round(subtotalMesa*0.08);
  const updates={};
  mesaOrds.forEach(o=>{
    updates["orders/"+o.id+"/metodoPago"]=pago;
    updates["orders/"+o.id+"/propinaCobrada"]=propinaMesa;
    updates["orders/"+o.id+"/impoconsumoCobrado"]=impoconsumoMesa;
    updates["orders/"+o.id+"/subtotalCobrado"]=subtotalMesa;
    updates["orders/"+o.id+"/status"]="entregado";
    updates["orders/"+o.id+"/facturaNum"]=numFac;
    // Guardar el precio final de los especiales/según-peso directamente en el pedido
    o.items.forEach((it,idx)=>{
      if(it.price==null||it.price===0){
        const p=window._preciosTemp[it.id]||0;
        if(p>0)updates["orders/"+o.id+"/items/"+idx+"/price"]=p;
      }
    });
  });
  await db.ref().update(updates);
  showToast("✓ Mesa "+mesa+" cerrada");
  cerrarDetalle();
}

function guardarPrecioEspecial(orderId,itemId,inputId){
  const el=document.getElementById(inputId);
  const val=parseInt(el.value)||0;
  if(val<=0){alert("Escribe un precio válido");return;}
  const ord=ordersCache.find(o=>o.id===orderId);
  if(!ord){showToast("Ese pedido ya no existe (puede que se haya modificado). Actualiza la lista.","#b3402f");renderAdmin();return;}
  const idx=ord.items.findIndex(it=>it.id===itemId);
  if(idx===-1){showToast("Ese producto ya cambió, actualizando la lista…","#b3402f");renderAdmin();return;}
  db.ref("orders/"+orderId+"/items/"+idx+"/price").set(val).then(()=>showToast("✓ Precio guardado"));
}
function setPrecioTemp(key,val){
  if(!window._preciosTemp)window._preciosTemp={};
  window._preciosTemp[key]=parseInt(val)||0;
  renderDetalleMesa(detalleMesa);
  const el=document.getElementById("precio-temp-"+key);
  if(el){el.focus();const p=String(el.value).length;el.setSelectionRange(p,p);}
}
function saveInventory(e){e.preventDefault();const form=e.target;const updates={};MENU.forEach(group=>{group.items.forEach(item=>{const el=form.elements[item.id];if(el){const v=el.value.trim();updates["inventory/"+item.id]=v===""?null:parseInt(v)||0;}});});db.ref().update(updates).then(()=>showToast("✓ Inventario guardado"));}
function savePreciosVar(e){e.preventDefault();const form=e.target;const updates={};MENU.flatMap(g=>g.items).filter(i=>i.price===null).forEach(item=>{const el=form.elements[item.id];if(el){const v=el.value.trim();updates["precios_var/"+item.id]=v===""?null:parseInt(v)||null;}});db.ref().update(updates).then(()=>showToast("✓ Precios guardados"));}
function exportarCierreCSV(tot,ef,tar,tra,cuentas,mesas){
  const fecha=new Date().toLocaleDateString("es-CO",{weekday:"long",day:"2-digit",month:"long",year:"numeric"});
  const rows=[
    ["Cierre de Caja",fecha],
    [],
    ["Total del día",tot],
    ["Cuentas cerradas",cuentas],
    ["Mesas atendidas",mesas],
    ["Efectivo",ef],
    ["Tarjeta",tar],
    ["Transferencia",tra]
  ];
  descargarCSV("cierre_caja_"+todayStr()+".csv",rows);
}
function exportarHistorialCSV(){
  const grupos=window._historialGrupos||{};
  const filas=Object.values(grupos).sort((a,b)=>new Date(a.createdAt)-new Date(b.createdAt));
  if(filas.length===0){showToast("No hay datos para exportar en este período","#b3402f");return;}
  const rows=[["Mesa","Mesero","Fecha","Hora","Platos","Subtotal","Impoconsumo (8%)","Propina","Total","Método de pago","Estado","N° Factura"]];
  filas.forEach(g=>{
    const subtotal=g.items.reduce((s,it)=>s+(it.price||0)*it.qty,0);
    const impo=g.impoconsumoCobrado!=null?g.impoconsumoCobrado:Math.round(subtotal*0.08);
    const d=new Date(g.createdAt);
    const estado=g.statuses.has("entregado")&&g.statuses.size===1?"entregado":g.statuses.has("cancelado")&&g.statuses.size===1?"cancelado":Array.from(g.statuses).join(" / ");
    rows.push([g.table,g.mesero||"",d.toLocaleDateString("es-CO"),d.toLocaleTimeString("es-CO"),g.items.map(it=>it.qty+"x "+it.name).join(", "),subtotal,impo,g.propinaCobrada||0,subtotal+impo+(g.propinaCobrada||0),g.metodoPago||"",estado,g.facturaNum||""]);
  });
  descargarCSV("historial_"+(filtroDesde||todayStr())+"_a_"+(filtroHasta||todayStr())+".csv",rows);
}
function descargarCSV(filename,rows){
  const csv=rows.map(r=>r.map(c=>{const s=String(c==null?"":c).replace(/"/g,'""');return /[",\n;]/.test(s)?'"'+s+'"':s;}).join(";")).join("\r\n");
  const blob=new Blob(["\uFEFF"+csv],{type:"text/csv;charset=utf-8;"});
  const url=URL.createObjectURL(blob);
  const a=document.createElement("a");
  a.href=url;a.download=filename;
  document.body.appendChild(a);a.click();document.body.removeChild(a);
  URL.revokeObjectURL(url);
}
async function resetOrders(){
  const conf=prompt('⚠️ Esto borra TODOS los pedidos (activos e historial) para siempre.\nSe va a descargar un respaldo primero.\n\nEscribe BORRAR en mayúsculas para confirmar:');
  if(conf!=="BORRAR"){if(conf!==null)showToast("Cancelado — no se borró nada");return;}
  const snap=await db.ref("orders").once("value");
  const data=snap.val()||{};
  const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
  const url=URL.createObjectURL(blob);
  const a=document.createElement("a");
  a.href=url;a.download="respaldo_pedidos_"+todayStr()+".json";
  document.body.appendChild(a);a.click();document.body.removeChild(a);
  URL.revokeObjectURL(url);
  await db.ref("orders").remove();
  showToast("🗑 Todos los pedidos fueron borrados (respaldo descargado)");
  renderAdmin();
}
</script>
</body>
</html>
