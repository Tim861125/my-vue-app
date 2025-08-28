<template>
  <el-table
    :data="treeData"
    row-key="id"
    :tree-props="{ children: 'children' }"
    default-expand-all
    style="width: 100%"
  >
    <el-table-column type="selection" width="55" />
    <el-table-column prop="Name" label="Name" />
    <el-table-column prop="Description" label="Description" />
    <el-table-column label="Operations" width="140">
      <template #default="scope">
        <el-icon
          @click="startEdit(scope.row)"
          style="cursor: pointer; margin-right: 10px"
        >
          <Edit />
        </el-icon>
        <el-icon @click="confirmDelete(scope.row)" style="cursor: pointer">
          <Delete />
        </el-icon>
      </template>
    </el-table-column>
  </el-table>

  <!-- 編輯對話框 -->
  <el-dialog v-model="editDialogVisible" title="編輯節點" width="30%">
    <el-form :model="editForm">
      <el-form-item label="Name">
        <el-input v-model="editForm.Name" />
      </el-form-item>
      <el-form-item label="Description">
        <el-input v-model="editForm.Description" />
      </el-form-item>
    </el-form>
    <template #footer>
      <el-button @click="editDialogVisible = false">取消</el-button>
      <el-button type="primary" @click="saveEdit">儲存</el-button>
    </template>
  </el-dialog>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { ElMessageBox, ElMessage } from "element-plus";
import { Edit, Delete } from "@element-plus/icons-vue";
// 原始 XML 字串
const xmlString = `<?xml version="1.0" encoding="utf-8"?>
<node id="root" nextID="44" Name="產品分類" Description="產品分類">
    <node id="n15" Name="3C" Description="三元">
        <node id="n20" Name="GaP" Description="GaP">
        </node>
        <node id="n21" Name="SR" Description="SH Super Red">
        </node>
        <node id="n22" Name="UR" Description="DDH Super Red">
        </node>
        <node id="n19" Name="VPE" Description="Vapor Phase Epitaxy">
        </node>
    </node>
    <node id="n2" Name="4C" Description="四元">
        <node id="n3" Name="HB" Description="High Brightness">
            <node id="n39" Name="GaP" Description="GaP">
            </node>
            <node id="n40" Name="ITO" Description="ITO">
            </node>
        </node>
        <node id="n8" Name="Power Chip" Description="19mil or more">
        </node>
        <node id="n7" Name="UHB" Description="Ultra HB">
            <node id="n36" Name="*Flip Chip" Description="Flip Chip (未正式量產)">
            </node>
            <node id="n38" Name="Aquarius" Description="Aquarius">
            </node>
            <node id="n11" Name="GB" Description="GB">
            </node>
            <node id="n10" Name="MB" Description="MB">
            </node>
            <node id="n9" Name="OMA" Description="OMA">
            </node>
            <node id="n37" Name="Phoenix" Description="Phoenix">
            </node>
        </node>
    </node>
    <node id="n16" Name="IR" Description="InfraRed">
        <node id="n23" Name="LPE" Description="Liquid Phase Epitaxy">
            <node id="n25" Name="CIR" Description="Conventional IR">
            </node>
            <node id="n26" Name="PSL" Description="Point Source Light">
            </node>
        </node>
        <node id="n24" Name="MOVPE" Description="Metal Organic Vapor Phase Epitaxy">
            <node id="n27" Name="Power IR" Description="Power IR">
            </node>
        </node>
    </node>
    <node id="n18" Name="LD" Description="Laser Diode">
        <node id="n30" Name="LD" Description="Laser Diode">
            <node id="n33" Name="Chip" Description="裸晶">
            </node>
            <node id="n32" Name="TO" Description="封裝完成">
            </node>
        </node>
        <node id="n31" Name="LED" Description="1260nm~1360nm LED">
            <node id="n35" Name="Chip" Description="裸晶">
            </node>
            <node id="n34" Name="TO" Description="封裝完成">
            </node>
        </node>
    </node>
    <node id="n4" Name="NC" Description="氮化物">
        <node id="n6" Name="ITO" Description="ITO">
        </node>
        <node id="n42" Name="Luna" Description="Luna">
        </node>
        <node id="n43" Name="Mars" Description="Mars">
        </node>
        <node id="n12" Name="Power Chip" Description="19mil or more">
        </node>
        <node id="n41" Name="Saturn" Description="Saturn">
        </node>
        <node id="n5" Name="TCL" Description="TCL">
        </node>
        <node id="n13" Name="Venus" Description="Venus">
        </node>
    </node>
    <node id="n17" Name="SD" Description="Silicon Detector">
        <node id="n29" Name="PD" Description="Photodiode">
        </node>
        <node id="n28" Name="PTR" Description="Phototransitor">
        </node>
    </node>
</node>`;

// 解析 XML 成 JS 樹狀結構
const parseXML = (xmlStr) => {
  const parser = new DOMParser();
  const xmlDoc = parser.parseFromString(xmlStr, "text/xml");
  const rootNode = xmlDoc.documentElement;

  const parseNode = (node) => {
    const children = Array.from(node.children).map(parseNode);
    return {
      id: node.getAttribute("id"),
      Name: node.getAttribute("Name"),
      Description: node.getAttribute("Description"),
      children: children.length > 0 ? children : undefined,
    };
  };

  return Array.from(rootNode.children).map(parseNode);
};

const treeData = ref([]);
treeData;
onMounted(() => {
  treeData.value = parseXML(xmlString);
});

// 編輯功能
const editDialogVisible = ref(false);
const editForm = ref({ id: "", Name: "", Description: "" });
let editingNode = null;

const startEdit = (row) => {
  editingNode = row;
  editForm.value = { ...row };
  editDialogVisible.value = true;
};

const getRootAttributes = (xmlStr) => {
  const parser = new DOMParser();
  const xmlDoc = parser.parseFromString(xmlStr, "text/xml");
  const rootNode = xmlDoc.documentElement;
  return {
    id: rootNode.getAttribute("id"),
    nextID: rootNode.getAttribute("nextID"),
  };
};

onMounted(() => {
  const rootAttrs = getRootAttributes(xmlString);
  console.log("Root ID:", rootAttrs.id);
  console.log("Next ID:", rootAttrs.nextID);
});

const saveEdit = () => {
  if (editingNode) {
    editingNode.Name = editForm.value.Name;
    editingNode.Description = editForm.value.Description;
    ElMessage.success("已更新節點資訊");
  }
  editDialogVisible.value = false;
};

// 刪除功能：遞迴搜尋與移除
const confirmDelete = (row) => {
  ElMessageBox.confirm(`確定要刪除節點「${row.Name}」嗎？`, "刪除確認", {
    type: "warning",
  })
    .then(() => {
      deleteNode(treeData.value, row.id);
      ElMessage.success("已刪除節點");
    })
    .catch(() => {});
};

// 遞迴刪除節點
const deleteNode = (nodes, id) => {
  for (let i = 0; i < nodes.length; i++) {
    if (nodes[i].id === id) {
      nodes.splice(i, 1);
      return true;
    }
    if (nodes[i].children && deleteNode(nodes[i].children, id)) {
      // 若刪除後 children 為空，移除 children 屬性
      if (nodes[i].children.length === 0) delete nodes[i].children;
      return true;
    }
  }
  return false;
};
</script>
