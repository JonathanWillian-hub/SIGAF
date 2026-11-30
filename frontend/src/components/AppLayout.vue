<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import {
  LayoutDashboard, CalendarClock, RefreshCcw, ClipboardCheck, BarChart3, History, Users,
  Search, Bell, LogOut, HelpCircle, Plus, MoreHorizontal, X, UserRound, LifeBuoy, Gauge,
} from 'lucide-vue-next';
import Avatar from './Avatar.vue';
import icone from '../assets/sigaf-icone.png';
import nomeMarca from '../assets/sigaf-nome.png';
import { useAuth } from '../stores/auth.js';
import { api } from '../services/api.js';
import { PERFIS, dataHoraBR } from '../utils/formatos.js';
import { inicioDo } from '../router.js';

const auth = useAuth();
const rota = useRoute();
const router = useRouter();

const SUPORTE = { to: '/chamados', rotulo: 'Suporte', curto: 'Suporte', icone: LifeBuoy };
const menu = computed(() => {
  if (auth.ehAdmin) {
    return [
      { to: '/sistema', rotulo: 'Painel do sistema', curto: 'Painel', icone: Gauge },
      { to: '/cadastros', rotulo: 'Usuários e setores', curto: 'Usuários', icone: Users },
      { to: '/chamados', rotulo: 'Chamados', curto: 'Chamados', icone: LifeBuoy },
      { to: '/relatorios', rotulo: 'Relatórios', curto: 'Relatórios', icone: BarChart3 },
    ];
  }
  return [
    { to: '/', rotulo: 'Dashboard', curto: 'Início', icone: LayoutDashboard },
    { to: '/atividades', rotulo: 'Atividades', curto: 'Atividades', icone: CalendarClock },
    { to: '/substituicoes', rotulo: 'Substituições', curto: 'Substituições', icone: RefreshCcw },
    ...(auth.ehGestao ? [
      { to: '/homologacao', rotulo: 'Homologação', curto: 'Homologar', icone: ClipboardCheck },
      { to: '/relatorios', rotulo: 'Relatórios', curto: 'Relatórios', icone: BarChart3 },
      { to: '/auditoria', rotulo: 'Auditoria', curto: 'Auditoria', icone: History },
      { to: '/cadastros', rotulo: 'Minha equipe', curto: 'Equipe', icone: Users },
    ] : []),
    SUPORTE,
  ];
});
const inicio = computed(() => inicioDo(auth.perfil));

const menuCelular = computed(() => menu.value.slice(0, 4));
const menuMais = computed(() => menu.value.slice(4));
const abrirMais = ref(false);
const maisAtivo = computed(() => menuMais.value.some((i) => ativo(i.to)));

const tituloTopo = computed(() => {
  if (rota.path === '/cadastros') return auth.ehAdmin ? 'Usuários e setores' : 'Minha equipe';
  if (rota.path.startsWith('/chamados') && auth.ehAdmin) return 'Chamados';
  return rota.meta.titulo;
});

const ativo = (to) => (to === '/' ? rota.path === '/' : rota.path.startsWith(to));
const mostrarAtalhoNovo = computed(() => auth.ehGestao && ['/', '/atividades', '/substituicoes'].includes(rota.path));

const busca = ref('');
function buscar() {
  router.push({ path: '/atividades', query: busca.value.trim() ? { busca: busca.value.trim() } : {} });
  busca.value = '';
}

const notificacoes = ref({ itens: [], naoLidas: 0 });
const abrirNotif = ref(false);
const abrirUsuario = ref(false);
let timer;
async function carregarNotificacoes() {
  try { notificacoes.value = await api.get('/notificacoes'); } catch {  }
}
async function marcarTodas() {
  await api.patch('/notificacoes/lidas');
  await carregarNotificacoes();
}
async function abrirNotificacao(n) {
  abrirNotif.value = false;
  if (!n.lida) await api.patch(`/notificacoes/${n.id}/lida`);
  carregarNotificacoes();
  if (n.link) router.push(n.link);
}
function fecharMenus(e) {
  if (!e.target.closest('.pop-notif')) abrirNotif.value = false;
  if (!e.target.closest('.pop-usuario')) abrirUsuario.value = false;
}
function sair() {
  abrirMais.value = false;
  auth.sair();
  router.push('/login');
}

// Atalho de testes (só em "npm run dev"): troca de conta sem digitar e-mail/senha.
const modoDev = import.meta.env.DEV;
const SENHA_DEMO = 'Sigaf@2026';
const CONTAS_DEMO = [
  { nome: 'Patrícia Moura', setor: 'Logística & Expedição', email: 'gestor@sigaf.com' },
  { nome: 'Ricardo Teles', setor: 'Manutenção Industrial', email: 'gestor.manutencao@sigaf.com' },
  { nome: 'Fernanda Rocha', setor: 'Operações Gerais', email: 'gestor.operacoes@sigaf.com' },
  { nome: 'Carlos Mendes', setor: 'Tecnologia da Informação', email: 'gestor.ti@sigaf.com' },
  { nome: 'Juliana Prado', setor: 'Recursos Humanos', email: 'gestor.rh@sigaf.com' },
  { nome: 'Eduardo Nunes', setor: 'Recepção e Triagem', email: 'gestor.recepcao@sigaf.com' },
  { nome: 'Colaborador', setor: 'Conta de demonstração', email: 'colaborador@sigaf.com' },
  { nome: 'Administrador', setor: 'Conta de demonstração', email: 'admin@sigaf.com' },
];
const outrasContas = computed(() => CONTAS_DEMO.filter((c) => c.email !== auth.usuario?.email));
const trocando = ref('');
async function trocarConta(conta) {
  trocando.value = conta.email;
  try {
    await auth.login(conta.email, SENHA_DEMO);
    window.location.assign(inicioDo(auth.perfil));
  } catch (e) {
    trocando.value = '';
    alert(`Não foi possível entrar como ${conta.email}: ${e.message}`);
  }
}

watch(() => rota.fullPath, () => { abrirMais.value = false; });

onMounted(() => {
  carregarNotificacoes();
  timer = setInterval(carregarNotificacoes, 20000);
  document.addEventListener('click', fecharMenus);
});
onBeforeUnmount(() => {
  clearInterval(timer);
  document.removeEventListener('click', fecharMenus);
});

defineExpose({ carregarNotificacoes });
</script>

<template>
  <div class="layout">
    <aside class="sidebar">
      <RouterLink :to="inicio" class="logo" title="SIGAF">
        <img :src="icone" alt="SIGAF" />
      </RouterLink>
      <nav class="nav">
        <RouterLink v-for="item in menu" :key="item.to" :to="item.to" class="nav-item" :class="{ ativo: ativo(item.to) }" :aria-label="item.rotulo">
          <component :is="item.icone" :size="20" :stroke-width="1.8" />
          <span class="dica">{{ item.rotulo }}</span>
        </RouterLink>
      </nav>
      <div class="base">
        <RouterLink to="/perfil" class="nav-item" :class="{ ativo: ativo('/perfil') }" aria-label="Meu perfil">
          <UserRound :size="20" :stroke-width="1.8" /><span class="dica">Meu perfil</span>
        </RouterLink>
        <a class="nav-item" href="https://github.com/JonathanWillian-hub/SIGAF" target="_blank" rel="noopener" aria-label="Ajuda">
          <HelpCircle :size="20" :stroke-width="1.8" /><span class="dica">Documentação</span>
        </a>
      </div>
    </aside>

    <div class="principal">
      <header class="topo">
        <RouterLink :to="inicio" class="logo-celular" aria-label="Início">
          <img :src="icone" alt="" />
        </RouterLink>
        <span class="titulo-topo">{{ tituloTopo }}</span>
        <img :src="nomeMarca" alt="SIGAF" class="marca-topo" />

        <form v-if="!auth.ehAdmin" class="busca" role="search" @submit.prevent="buscar">
          <Search :size="16" />
          <input v-model="busca" placeholder="Buscar por colaborador ou matrícula" aria-label="Buscar registros" />
        </form>

        <div class="acoes">
          <div class="pop-notif">
            <button class="btn btn-ghost btn-icon sino" aria-label="Notificações" @click="abrirNotif = !abrirNotif">
              <Bell :size="19" />
              <span v-if="notificacoes.naoLidas" class="ponto">{{ notificacoes.naoLidas }}</span>
            </button>
            <div v-if="abrirNotif" class="pop">
              <div class="pop-head">
                <strong>Notificações</strong>
                <button v-if="notificacoes.naoLidas" class="btn btn-ghost btn-sm" @click="marcarTodas">Marcar como lidas</button>
              </div>
              <div v-if="!notificacoes.itens.length" class="vazio muted">Nenhuma notificação.</div>
              <button v-for="n in notificacoes.itens" :key="n.id" class="notif" :class="{ nova: !n.lida }" @click="abrirNotificacao(n)">
                <span class="titulo">{{ n.titulo }}</span>
                <span class="msg">{{ n.mensagem }}</span>
                <span class="quando">{{ dataHoraBR(n.criadaEm) }}</span>
              </button>
            </div>
          </div>

          <div class="pop-usuario">
            <button class="usuario" :aria-label="`Conta de ${auth.usuario?.nome}`" @click="abrirUsuario = !abrirUsuario">
              <Avatar :nome="auth.usuario?.nome" :foto="auth.usuario?.foto" :tamanho="32" redondo />
              <span class="info">
                <strong>{{ auth.usuario?.nome }}</strong>
                <small>{{ PERFIS[auth.perfil] }}</small>
              </span>
            </button>
            <div v-if="abrirUsuario" class="pop pop-menor">
              <div class="pop-head pessoa">
                <Avatar :nome="auth.usuario?.nome" :foto="auth.usuario?.foto" :tamanho="40" redondo />
                <div class="stack">
                  <strong>{{ auth.usuario?.nome }}</strong>
                  <span class="muted small truncate">{{ auth.usuario?.email }}</span>
                  <span class="muted small">{{ PERFIS[auth.perfil] }}, {{ auth.usuario?.setorNome || 'sem setor' }}</span>
                </div>
              </div>
              <RouterLink to="/perfil" class="item-menu neutro" @click="abrirUsuario = false"><UserRound :size="16" /> Meu perfil</RouterLink>
              <div v-if="modoDev" class="trocar-conta">
                <span class="trocar-titulo">Trocar de conta (teste)</span>
                <button v-for="c in outrasContas" :key="c.email" class="conta-demo" :disabled="Boolean(trocando)" @click="trocarConta(c)">
                  <Avatar :nome="c.nome" :tamanho="26" redondo />
                  <span class="stack">
                    <strong>{{ trocando === c.email ? 'Entrando…' : c.nome }}</strong>
                    <small class="muted">{{ c.setor }}</small>
                  </span>
                </button>
              </div>
              <button class="item-menu" @click="sair"><LogOut :size="16" /> Sair do sistema</button>
            </div>
          </div>
        </div>
      </header>

      <main class="conteudo">
        <slot />
      </main>
    </div>

    <nav class="barra-celular" aria-label="Menu principal">
      <RouterLink v-for="item in menuCelular" :key="item.to" :to="item.to" class="item-celular" :class="{ ativo: ativo(item.to) }">
        <component :is="item.icone" :size="21" :stroke-width="1.8" />
        <span>{{ item.curto }}</span>
      </RouterLink>
      <button v-if="menuMais.length" type="button" class="item-celular" :class="{ ativo: maisAtivo || abrirMais }" @click="abrirMais = true">
        <MoreHorizontal :size="21" :stroke-width="1.8" />
        <span>Mais</span>
      </button>
    </nav>

    <RouterLink v-if="mostrarAtalhoNovo" to="/atividades/nova" class="fab" aria-label="Novo registro">
      <Plus :size="24" :stroke-width="2.2" />
    </RouterLink>

    <Teleport to="body">
      <div v-if="abrirMais" class="folha-fundo" @click.self="abrirMais = false">
        <div class="folha" role="dialog" aria-label="Mais opções">
          <div class="folha-topo">
            <RouterLink to="/perfil" class="folha-pessoa">
              <Avatar :nome="auth.usuario?.nome" :foto="auth.usuario?.foto" :tamanho="40" redondo />
              <div class="stack">
              <strong>{{ auth.usuario?.nome }}</strong>
              <span class="muted small">{{ PERFIS[auth.perfil] }}, {{ auth.usuario?.setorNome || 'sem setor' }}</span>
              </div>
            </RouterLink>
            <button class="btn btn-ghost btn-icon" aria-label="Fechar" @click="abrirMais = false"><X :size="18" /></button>
          </div>
          <RouterLink v-for="item in menuMais" :key="item.to" :to="item.to" class="folha-item" :class="{ ativo: ativo(item.to) }">
            <component :is="item.icone" :size="19" /> {{ item.rotulo }}
          </RouterLink>
          <RouterLink to="/perfil" class="folha-item" :class="{ ativo: ativo('/perfil') }"><UserRound :size="19" /> Meu perfil</RouterLink>
          <button class="folha-item sair" @click="sair"><LogOut :size="19" /> Sair do sistema</button>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<style scoped>
.layout { display: flex; min-height: 100vh; }
.sidebar {
  position: fixed; inset: 0 auto 0 0; width: var(--sidebar); background: var(--bg); border-right: 1px solid var(--border);
  display: flex; flex-direction: column; align-items: center; padding: 14px 0; z-index: 20;
}
.logo {
  width: 32px; height: 32px; border-radius: 10px; transition: transform .2s, filter .2s;
  filter: drop-shadow(0 6px 14px rgba(139,92,246,.35));
  display: grid; place-items: center; margin: 5px 0 24px;
}
.logo:hover { transform: scale(1.06); filter: drop-shadow(0 8px 18px rgba(167,139,250,.55)); }
.logo img { width: 100%; height: 100%; display: block;
}
.nav { display: flex; flex-direction: column; gap: 8px; }
.nav-item {
  position: relative; width: 42px; height: 42px; border-radius: 10px; display: grid; place-items: center;
  color: var(--muted); transition: background .15s, color .15s;
}
.nav-item:hover { background: var(--surface-2); color: var(--text); text-decoration: none; }
.nav-item.ativo {
  background: linear-gradient(180deg, rgba(167,139,250,.22), rgba(167,139,250,.08)); color: #ddd6fe;
  box-shadow: inset 0 0 0 1px rgba(167,139,250,.35), 0 6px 16px -8px rgba(139,92,246,.8);
}
.nav-item.ativo::before { content: ''; position: absolute; left: -11px; top: 10px; bottom: 10px; width: 3px; border-radius: 0 3px 3px 0; background: var(--accent); }
.dica {
  position: absolute; left: 52px; background: var(--surface-3); color: var(--text); border: 1px solid var(--border-strong);
  padding: 5px 10px; border-radius: 6px; font-size: 12.5px; white-space: nowrap; pointer-events: none;
  opacity: 0; transform: translateX(-4px); transition: all .12s; z-index: 30;
}
.nav-item:hover .dica { opacity: 1; transform: none; }
.base { margin-top: auto; padding-top: 12px; border-top: 1px solid var(--border); }

.principal { flex: 1; margin-left: var(--sidebar); min-width: 0; }
.topo {
  position: sticky; top: 0; z-index: 15; height: 60px; display: flex; align-items: center; gap: 16px;
  padding: 0 24px; background: rgba(17,17,19,.88); backdrop-filter: blur(10px); border-bottom: 1px solid var(--border);
}
.logo-celular, .marca-topo { display: none; }
.titulo-topo { font-weight: 600; font-size: 14px; color: var(--text-2); white-space: nowrap; }
.busca {
  margin-left: auto; display: flex; align-items: center; gap: 8px; height: 36px; width: 300px; padding: 0 10px;
  background: var(--surface); border: 1px solid var(--border); border-radius: 8px; color: var(--muted);
}
.busca:focus-within { border-color: var(--accent); }
.busca input { flex: 1; min-width: 0; background: transparent; border: 0; outline: none; color: var(--text); font: 13.5px var(--font); }
.acoes { display: flex; align-items: center; gap: 8px; margin-left: auto; }
.sino { position: relative; }
.ponto {
  position: absolute; top: 2px; right: 1px; min-width: 16px; height: 16px; padding: 0 4px; border-radius: 8px;
  background: #fb7185; color: #fff; font-size: 10px; font-weight: 700; display: grid; place-items: center;
}
.pop-notif, .pop-usuario { position: relative; }
.pop {
  position: absolute; right: 0; top: 46px; width: 360px; max-height: 460px; overflow: auto; background: var(--surface-2);
  border: 1px solid var(--border-strong); border-radius: 12px; box-shadow: 0 18px 40px rgba(0,0,0,.5); z-index: 40;
}
.pop-menor { width: 260px; }
.pop-head { display: flex; align-items: center; justify-content: space-between; gap: 8px; padding: 12px 14px; border-bottom: 1px solid var(--border); }
.pop-head.col { flex-direction: column; align-items: flex-start; gap: 2px; }
.vazio { padding: 18px 14px; }
.notif {
  display: flex; flex-direction: column; gap: 3px; width: 100%; text-align: left; background: transparent; border: 0;
  border-bottom: 1px solid var(--border); padding: 12px 14px; color: var(--text); cursor: pointer; font: inherit;
}
.notif:hover { background: var(--surface-3); }
.notif.nova { box-shadow: inset 3px 0 0 var(--accent); }
.notif .titulo { font-weight: 600; font-size: 13.5px; }
.notif .msg { color: var(--text-2); font-size: 12.5px; }
.notif .quando { color: var(--muted); font-size: 11.5px; }
.usuario { display: flex; align-items: center; gap: 10px; background: transparent; border: 1px solid transparent; border-radius: 10px; padding: 4px 8px 4px 4px; color: var(--text); cursor: pointer; font: inherit; }
.usuario:hover { background: var(--surface-2); }
.usuario .info { display: flex; flex-direction: column; text-align: left; line-height: 1.2; }
.usuario .info strong { font-size: 13px; font-weight: 600; }
.usuario .info small { color: var(--muted); font-size: 11.5px; }
.item-menu { display: flex; align-items: center; gap: 10px; width: 100%; padding: 12px 14px; background: transparent; border: 0; color: var(--red); cursor: pointer; font: 500 14px var(--font); }
.item-menu:hover { background: var(--surface-3); text-decoration: none; }
.item-menu.neutro { color: var(--text); border-bottom: 1px solid var(--border); }
.trocar-conta { display: flex; flex-direction: column; max-height: 280px; overflow-y: auto; padding: 6px 0; border-bottom: 1px solid var(--border); }
.trocar-titulo { padding: 6px 14px; font: 600 11px var(--font); text-transform: uppercase; letter-spacing: .04em; color: var(--text-muted, #8b8b99); }
.conta-demo { display: flex; align-items: center; gap: 10px; width: 100%; padding: 8px 14px; background: transparent; border: 0; color: var(--text); cursor: pointer; text-align: left; font: 500 13px var(--font); }
.conta-demo:hover:not(:disabled) { background: var(--surface-3); }
.conta-demo:disabled { opacity: .6; cursor: wait; }
.conta-demo small { font-size: 11px; }
.pop-head.pessoa { justify-content: flex-start; gap: 12px; }
.pop-head.pessoa .stack { min-width: 0; gap: 1px; }
.folha-pessoa { display: flex; align-items: center; gap: 12px; color: var(--text); min-width: 0; }
.folha-pessoa:hover { text-decoration: none; }

.barra-celular, .fab { display: none; }

@media (max-width: 1100px) { .busca { width: 220px; } .usuario .info { display: none; } }
@media (max-width: 760px) {
  .sidebar { display: none; }
  .principal { margin-left: 0; }
  .topo { height: 54px; padding: 0 12px 0 16px; gap: 10px; }
  .logo-celular { display: grid; place-items: center; width: 30px; height: 30px; }
  .logo-celular img { width: 30px; height: 30px; display: block; }
  .titulo-topo { display: none; }
  .marca-topo { display: block; height: 20px; width: auto; }
  .busca { display: none; }
  .acoes { margin-left: auto; gap: 2px; }
  .usuario { padding: 2px; }
  .pop { position: fixed; left: 12px; right: 12px; top: 60px; width: auto; }

  .barra-celular {
    position: fixed; inset: auto 0 0 0; z-index: 20; display: flex; height: calc(62px + env(safe-area-inset-bottom));
    padding: 4px 6px env(safe-area-inset-bottom); background: rgba(17,17,19,.96); backdrop-filter: blur(10px);
    border-top: 1px solid var(--border);
  }
  .item-celular {
    flex: 1 1 0; min-width: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 3px;
    color: var(--muted); font: 500 10.5px var(--font); background: none; border: 0; border-radius: 10px; cursor: pointer;
  }
  .item-celular span { max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .item-celular:hover { text-decoration: none; }
  .item-celular.ativo { color: #c4b5fd; }
  .item-celular.ativo svg { filter: drop-shadow(0 0 6px rgba(167,139,250,.45)); }

  .fab {
    position: fixed; right: 16px; bottom: calc(76px + env(safe-area-inset-bottom)); z-index: 21; display: grid; place-items: center;
    width: 52px; height: 52px; border-radius: 16px; background: var(--accent); color: var(--accent-ink);
    box-shadow: 0 10px 24px rgba(139,92,246,.35);
  }
}

.folha-fundo { position: fixed; inset: 0; z-index: 60; background: rgba(0,0,0,.55); display: flex; align-items: flex-end; }
.folha {
  width: 100%; background: var(--surface); border-top: 1px solid var(--border-strong); border-radius: 18px 18px 0 0;
  padding: 8px 10px calc(14px + env(safe-area-inset-bottom)); animation: subir .18s ease-out;
}
@keyframes subir { from { transform: translateY(30px); opacity: 0; } }
.folha-topo { display: flex; align-items: center; justify-content: space-between; padding: 10px 8px 12px; border-bottom: 1px solid var(--border); margin-bottom: 6px; }
.folha-item {
  display: flex; align-items: center; gap: 12px; width: 100%; padding: 14px 10px; border-radius: 10px; color: var(--text);
  font: 500 15px var(--font); background: none; border: 0; cursor: pointer; text-align: left;
}
.folha-item:hover { background: var(--surface-2); text-decoration: none; }
.folha-item.ativo { color: #c4b5fd; }
.folha-item.sair { color: var(--red); }
</style>
